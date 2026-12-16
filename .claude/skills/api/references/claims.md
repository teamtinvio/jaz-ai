# Claims: Records, Lifecycle, Bulk + Claim Settings

The employee-expense **Claims** feature. This reference covers the **claim records**
(search / edit / lifecycle / bulk) and the **Claim Settings** master data (types /
profiles / posting rules). Claim → journal conversion + employee payouts are a
separate surface.

## Bill vs claim routing + self-claims (agent)

A receipt is a BILL (a vendor's invoice) or a CLAIM (an employee's reimbursed expense):
different tools. Decide by intent, else by capability: call `get_my_context` and read
`moduleRoles`: PURCHASES ≠ NO_ACCESS → bill (`create_transaction_from_document`); else
EMPLOYEE_CLAIMS ≠ NO_ACCESS → claim (`create_claim_from_attachment`). The always-on
`claims-routing` policy carries the full rule.

`create_claim_from_attachment` makes an async DRAFT born **BOUND to the uploader's own
employee** automatically (server resolves it at enqueue); no `search_claims` +
`update_claim` post-hoc bind. To file for someone ELSE, pass `employeeResourceId` (from
`search_employees`); the server gates that to a claims Manager/Admin (surface its error,
don't pre-check). No bound employee on the uploader (a service / shared-key identity) →
the server leaves it unbound; relay that ("not set up for claims"), don't invent one. The
OCR'd draft may also carry no `reference`; if a later submit returns
`CLAIM_REFERENCE_REQUIRED_AT_SUBMIT`, read the next number with `get_next_reference` (type
`CLAIM`) and pass it as `reference` on `update_claim` (it has no autoReference).

## Claim records (`claims` + `claim_processing` namespaces)

CLI: `clio claims …`. A claim is born DRAFT via **`create_claim`** (bare create),
document attachment, or conversion, then mutated. No bare list; `search_claims` is the list.

### Status flow (server-enforced; surface the 422, don't pre-validate)

`DRAFT → FOR_APPROVAL → PROCESSED → FINALIZED`, with `REJECTED` / `CANCELLED` branches.
Labels: `FOR_APPROVAL` "For Approval", `PROCESSED` "Processed" (approved, not posted yet),
`FINALIZED` "Finalized" (posted to the journal). A search or filter with any other value
(the old SUBMITTED / APPROVED / CONVERTED included) finds nothing; Clio refuses it.

| Action | Tool | Legal from | Body |
|--------|------|-----------|------|
| Create | `create_claim` | n/a | `valueDate` + `currencyCode` required; vendor = `contactResourceId` XOR `vendorName`; `saveAsDraft` defaults true (→ DRAFT), false validates + submits (→ FOR_APPROVAL); **`reference` required when submitting** |
| Edit | `update_claim` | DRAFT (its own employee, or a claims Manager or Admin); FOR_APPROVAL or PROCESSED, un-posted too (a claims Manager or Admin only; the status and employee stay, and a PROCESSED claim keeps its claim profile, approver, currency and rate: `CLAIM_FIELD_LOCKED_AFTER_APPROVAL`). FINALIZED, REJECTED, CANCELLED: `CLAIM_NOT_EDITABLE` | partial; `claimItems` non-empty REPLACES all, `[]` clears |
| Submit | `submit_claim` (or `update_claim` saveAsDraft=false) | DRAFT | none (the claim must already carry a `reference`) |
| Approve | `approve_claim` | FOR_APPROVAL (→ PROCESSED) | none |
| Reject | `reject_claim` | FOR_APPROVAL / PROCESSED | `rejectionReason` (1-1000) |
| Cancel | `cancel_claim` | DRAFT / FOR_APPROVAL | `cancellationReason` (1-1000) |
| Unpost | `unpost_claim` | FINALIZED | none (reverses conversion → PROCESSED with `unposted: true`; convert again, reject, or a claims Manager or Admin edits it) |
| Delete | `delete_claim` | DRAFT / REJECTED / CANCELLED | none |

Single lifecycle ops are **SYNC** and return the updated claim. Illegal transitions
return `422` with a clear code, e.g. `CLAIM_NOT_SUBMITTABLE` ("Only DRAFT claims can
be submitted (current status: PROCESSED)"). Don't pre-check; call and surface the error. Match on the code, never the message text.

**`reference` is mandatory at submit.** Any path that lands a claim in FOR_APPROVAL (
`create_claim`/`update_claim` with `saveAsDraft:false`, `submit_claim`, or
`bulk_submit_claims`) requires a non-empty `reference`; omitting it returns
`422 CLAIM_REFERENCE_REQUIRED_AT_SUBMIT`. A DRAFT (the default) saves without one; set
one via `update_claim` before submitting. Don't pre-validate; surface the 422.

**Tax under an INCLUSIVE profile.** If the claim's profile has `taxMode: INCLUSIVE`, every
line must carry a tax profile to **submit**, else `422 CLAIM_SUBMIT_TAX_REQUIRED_INCLUSIVE`
("the claim must be tax-inclusive and every line item must carry a tax profile"). Lines
inherit tax from their **claim type's** `taxProfileResourceId`, so under an INCLUSIVE org,
give claim types a tax profile (e.g. Standard-Rated Purchases) and they just work. DRAFT
saves without tax; only submit enforces it. A `NO_TAX` profile has no such requirement.

### Visibility & approval (server-enforced; don't replicate client-side)

- **Manager pending-approval scope**: a manager's pending queue is the claims they
  approve MINUS their own submissions (you can't approve your own).
- **Designated approver can't edit**: the approver on a claim can't edit it; only the
  owner/submitter edits the DRAFT.
- **Manager sees the whole org**: `search_employees` / `search_claims` for a manager span
  the full organisation; `get_employee` is visible to **INDIVIDUAL+** access.
- **Un-post reverts the whole group**: `unpost_claim` reverses the entire aggregation
  group the claim converted in (back to PROCESSED), not just the one claim.

### Bulk actions are ASYNC

`bulk_submit / approve / reject / cancel / delete_claims` (max 500 ids) return **HTTP 202**
+ a job handle `{ jobId, subscriptionFBPath, status: "QUEUED", totalRecords, totalChunks }`.
Per-item processing happens in the background; **poll `search_background_jobs` by `jobId`**
for results (a queued job doesn't pre-validate item state). bulk_reject/cancel take one
shared reason for the batch.

### Create semantics

`create_claim` is the bare create (no attachment). `valueDate` + `currencyCode` are
required; `contactResourceId` / `vendorName` are mutually exclusive (vendor is optional;
the server accepts a vendorless draft). `saveAsDraft` defaults **true** → DRAFT with relaxed
line validation; pass **false** to fully validate + submit in one call (→ FOR_APPROVAL). Line
items and custom fields use the same shape as `update_claim`; `tags` is the claim's list.

### Update semantics (verified live)

`update_claim` is **partial**: omitted fields are unchanged; no GET-merge needed for
scalars. `claimItems` is a **full replacement set** (non-empty replaces every line,
`[]` clears, omit = no change). Attachments are per-row upsert (resourceId = edit, omit =
add, `deleted:true` = remove); `delete_claim_attachment` removes one and returns the claim.
`contactResourceId` and `vendorName` are mutually exclusive. `tags` is a change,
`{ add, remove }`: the tool reads the claim and sends its tags with the change applied,
because a list sent on the PUT replaces every tag.

### Approval email (`approvalEmailEnabled`)

The employee is emailed when their claim is approved, if the claim's `approvalEmailEnabled` is on.
`create_claim` / `update_claim` take it (Admin or Claims Manager only; a refusal comes from the
platform): omitted on create means the claim profile's setting (off without a profile), omitted on
update means no change, so never send `false` as a default. `create_claim_profile` /
`update_claim_profile` take it as the setting new claims on the profile start with (create omitted =
false, update omitted = no change; existing claims keep their own). An employee with no email address
gets none; the approval still goes through. Claims and claim profiles return it on get and search.

### Pickers (bare arrays)

`get_claim_tracking_tags` and `get_claim_custom_field_values` return a **bare array**,
not a `{data}` envelope.

### Conversion + payouts (`claim_processing`)

Turn PROCESSED claims into journal entries, and record books-only employee payouts.

- **`preview_claims_conversion`** (read) shows the journals a batch would produce:
  `{ expenseSubTotal, previewJournals, reimbursementDceCount, skippedDceCount }`, with
  non-PROCESSED claims under `erroredClaims`. **Always preview and confirm `erroredClaims`
  is empty before converting.** Needs a default posting rule or an explicit
  `postingRuleResourceId` (else `422 AGGREGATION_RULE_NOT_FOUND`).
- **`convert_claims_to_journal`** (write, atomic): `valueDate` (YYYY-MM-DD) required;
  `idempotencyKey` auto-generated (pass your own to dedup across calls; it must NOT start
  with `CONV:` / `CONV-`). Returns `{ committedJournalResourceIds, convertedClaimResourceIds,
  expenseSubTotal, idempotencyKey }`; the claim moves to **FINALIZED**.
  Reverse with `unpost_claim`. With `includeReimbursementPayout`, `payoutValueDate`
  (YYYY-MM-DD, on or after `valueDate`; omitted = `valueDate`) dates the recorded payouts and
  `payoutReference` (max 255; omitted or blank = generated) is printed on each. Without a
  recorded payout both are ignored, not refused.
- **Payout flow**: `POST` (journals only) or `POST_AND_RECORD` (+ a books-only
  reimbursement DCE). The real-money **disburse** path (PayMongo) is **not exposed**; this
  surface records, it never disburses.
- **`record_employee_payout`** (write): a books-only DCE (reimbursement or advance), no
  gateway transfer; `amount` / `paymentAccountResourceId` / `valueDate` required, `reference`
  auto-generated. Its `payoutFor` is `REIMBURSEMENT` / `ADVANCE` only.
- **`search_employee_payouts`** lists payouts (filter by employee, reference, payout
  status/type). `payoutType` takes exactly `DIRECT_ENTRY` (a recorded payout),
  `DISBURSEMENT` (a payment gateway payout) and `PAYRUN_PAYOUT` (a payrun's payouts,
  recorded or through the gateway, which the other two leave out); any other value is a 422.
  `DISBURSEMENT` / `DIRECT_ENTRY` rows originate from the gateway/conversion flows and are
  **read-only here** (this surface never disburses); `payoutType` is a different axis from
  `record_employee_payout`'s `payoutFor`. **Note the two views of one row:** a payout you
  record echoes `payoutType` `REIMBURSEMENT_PAYOUT` / `ADVANCE` in its create response, but
  `search_employee_payouts` then reports that same row as `DIRECT_ENTRY` (its books-only-DCE
  class); match payouts by `reference`/`employeeResourceId`, not by expecting the recorded
  type to reappear in search.
- **`create_claim_from_attachment`** (write, multipart): OCR a receipt into a DRAFT
  claim from a **file**, a **URL**, or **raw HTML** (an email body). **Wire field is
  `sourceURL` (capital URL)**, unlike the BT create-from-attachment's `sourceUrl`. On the
  email channel pass `attachmentId: "email-body"` to use the inbound body (the server
  renders HTML → PDF); when the host attaches a file to the call, omit all source args.
  The draft is born **bound to the uploader's own employee** automatically; pass
  `employeeResourceId` (claims Manager/Admin only) to file for someone else. CLI:
  `clio claims from-attachment (--file <path> | --source-url <url> | --html @<path>) [--employee <id>]`.
  Response is an async workflow handle; the claim appears in Drafts (no bind step needed).
  Until upstream classification enrichment is live, an OCR'd draft may carry only minimal
  extracted data; expect to fill lines via `update_claim`.

---

## Employees (`employees` namespace)

Claims members and payrun employees. CLI: `clio employees`. `list = search_employees`
(no bare list endpoint).

- **Eligibility.** Each employee has **Eligible for Claims** (`isEligibleClaims`) and **Eligible for
  Payruns** (`isEligiblePayruns`); at least one is on. Only claims-eligible employees can be given
  claims or advances, and only payruns-eligible ones can be put in a payrun. Both flags are returned
  by `get_employee` / `search_employees` / `search_employee_balances` and filter as `{"isEligiblePayruns": {"eq": true}}`.
  For a claim or advance picker search `isEligibleClaims` true; for a payrun, `isEligiblePayruns` true.
  Turning one off while in use is refused (see errors.md); turning Claims off keeps the claim profile.
  `update_employee` with a flag left out changes nothing.
- **`add_employee`**: **`name` is required.** Eligible for Claims needs `claimProfileResourceId`
  (on by default when one is given; without a profile: `422 EMPLOYEE_CLAIM_PROFILE_REQUIRED`).
  Eligible for Payruns is off unless `isEligiblePayruns` is true. A payroll-only employee is
  created with `isEligiblePayruns: true` and no profile. `userResourceId` is optional: omit it
  for an offline employee with no login. **`userResourceId` is the user's resourceId:
  read it as the `userResourceId` FIELD on an org-user (`search_org_users`), NOT the
  org-user record's own `resourceId`; passing the membership id returns
  `422 EMPLOYEE_USER_NOT_FOUND`.** Each user links to at most one employee per org. The link
  can be changed later: `update_employee` `userResourceId` relinks, `clearFields: ["userResourceId"]`
  unlinks. An **offline employee** (no user bound yet) can also arise via import; bind it with
  `bind_employee_user` or `update_employee` `userResourceId`. Dedups by email (per-org unique).
- **The approver comes from the claim profile, not the employee.** An employee's approver
  is `claimProfile.approverUserResourceId` (set on the Claim Profile); the employee record
  has no own approver field. To change who approves, edit the profile or move the employee
  to another profile. `claimProfileResourceId` is locked while the employee has unsettled claims.
- **`update_employee`** (partial): an omitted, `null` or `""` param is left unchanged (the
  tool drops them, because the raw API treats an explicit `null` on email, phone,
  managerEmployeeResourceId, employmentType or userResourceId, and `phone: ""`, as a clear).
  To clear, list the fields in **`clearFields`** (`email`, `phone`, `managerEmployeeResourceId`,
  `employmentType`, `userResourceId`); a field both set and cleared in one call is refused.
  One exception: `email: ""` is passed through and clears email, same as `clearFields: ["email"]`.
  `userResourceId` links or relinks the login user; `clearFields: ["userResourceId"]`
  unlinks it. **Archive with `active: false`** (reversible, prefer over `delete_employee`).
  `bind_employee_user` only binds an employee that has no user yet.
- **`delete_employee`**: server validates the employee is settled (else error). Prefer archive.
- **`search_employees`** / **`search_employee_balances`**: the second is the balance
  directory (per-currency reimbursement owed). `search_employee_payouts` lives in `claim_processing`.
  `get_employee` is visible to **INDIVIDUAL+** access; a **manager sees the whole org**. Both
  return the `manager`, `userBinding`, and `claimProfile` (carrying `approverUserResourceId`)
  companions; `originalUserResourceId` records the prior bound user if a User hard-delete
  later nulled `userResourceId`.
- **EmploymentType**: `FULL_TIME` `PART_TIME` `CONTRACTOR` `INTERN` `TEMPORARY` `CONSULTANT`.
- **Import**: `preprocess_employees_file` (sync: pass a sheet `fileUrl`, returns a row
  preview) → `import_employees` (`create`/`update`/`delete` arrays, **max 100 each**;
  sync-validates rows with row-level 422s, then queues an async job; poll
  `search_background_jobs`). Create rows need `name` + `claimProfileResourceId`;
  `userResourceId` is optional (omit for an offline employee).
  **Pay in the import** (rows take `payProfileResourceId` + `payFromDate`, `YYYY-MM-DD`): a new Payruns row
  (`isEligiblePayruns: true`), or an update turning Payruns on for an employee with no pay, needs both (an ACTIVE profile from
  `search_pay_profiles`); any other row may leave both out, never one alone. Ignored on claims-only rows. Refused for an archived
  employee. An employee who already has pay: the same profile with another day moves that pay's
  first day; another profile is refused, use `create_employee_pay_detail`. A profile that leaves a
  figure blank imports, and payruns skip the employee until `update_employee_pay_detail` sets it.
  `preprocess_employees_file` rows show `payChange` (`NEW`, `PAY_FROM_MOVED`, `null`),
  `payProfileResourceId`, `payProfileName` and `payFromDate` in epoch ms: send the UTC day back as
  `YYYY-MM-DD`. Clio refuses only a `payFromDate` that is not a real `YYYY-MM-DD` day before sending;
  the platform refuses a row missing pay or sending one field alone, naming row and column. After the job, a failed pay reads `<name> was saved, but their pay wasn't (...)`: the
  employee is saved. **Employee writes** (create, update, delete, bind user, import, preview) need the
  Employees Admin role for the signed-in user or the API key in use; a Claims Manager gets `NOT_HAVE_ENOUGH_PERMISSION`.

---

## Claim Settings (`claim_settings` + `posting_rules` namespaces)

Configuration for the employee-expense **Claims** feature (Settings → Claim Settings).
Three master-data entities, each with full CRUD + search. Employees, claims, and
claim → journal conversion build on top of this config (separate surface).

One MCP namespace wraps all three: **`claim_settings`**. CLI: `clio claim-types …`,
`clio claim-profiles …`, `clio posting-rules …`. Each entity supports
`list / get / search / create / update / delete`.

## Entities

| Entity | What it is | Key fields |
|--------|-----------|-----------|
| **Claim Type** | An expense category (e.g. "Travel", "Meals"). | `name` (unique/org), `expenseAccountResourceId`, `taxProfileResourceId`, `classifierConfig` |
| **Claim Profile** | A per-employee policy bundle (who approves, spend limits, which types are visible, the liability account). | `name` (unique/org), `approverUserResourceId`, `visibleClaimTypeIds[]`, `visibleTaxProfileIds[]`, `visibleClassifierIds[]`, `visibleVendorResourceIds[]`, `allowedCurrencies[]`, `minClaimAmount`, `maxClaimAmount`, `maxPerPeriodAmount`, `perPeriod`, `employeeBalanceAccountResourceId`, `taxMode`, `approvalEmailEnabled` |
| **Posting Rule** | How PROCESSED claims group into journals at conversion (the "Posting Rules" tab). | `name` (unique/org), `outerAxis`, `innerAxis`, `lineDescriptionTemplate`, `journalReferenceTemplate`, `defaultBankAccountResourceId`, `defaultIncludeReimbursementPayout`, `isDefault` |

## Enums (use EXACT values)

- **Claim Profile `perPeriod`**: `DAILY` `WEEKLY` `MONTHLY` `QUARTERLY` `YEARLY`
- **Claim Profile `taxMode`**: `NO_TAX` `INCLUSIVE`; `EXCLUSIVE` is reserved and **rejected** server-side.
- **Posting Rule `outerAxis`** (outer grouping): `PER_EMPLOYEE` `PER_VENDOR` `PER_PAIR` `ONE_BATCH` `PER_CLAIM`
- **Posting Rule `innerAxis`** (line aggregation): `RAW` `BY_CT_TP_NC` `BY_CT_TP_NC_EMPLOYEE` `BY_CT_TP_NC_VENDOR`

## Gotchas (verified live)

1. **Create returns the FULL entity** in `{ data: { … } }` (not just `{ resourceId }`). No follow-up `get_*` needed.
2. **Names are unique per org** (case-insensitive for claim types + posting rules). The `create_*` tools dedup by name and return the existing entity (`_guard: duplicate_skipped`) instead of 422-ing.
3. **`isDefault` auto-true for the first entity.** When an org has zero posting rules, the first one created becomes the default automatically.
4. **The default posting rule cannot be deleted** while it is the default → `422` ("set another rule as default first"). Promote another rule first, then delete.
5. **Updates are partial.** Omitted fields are unchanged. To NULL an optional field, pass it in `clearFields` (tool) / `--clear a,b` (CLI); these map to the API's `clear<Field>` flags. Posting rules have no clear flags (all fields stay set).
6. **`employeeBalanceAccountResourceId` must be a CURRENT_LIABILITY account** and is required before a profile's employees can be reimbursed at conversion. Once an employee on the profile has a non-zero balance, it can't be changed/cleared.
7. **Profile constraints (server-enforced):** `minClaimAmount ≤ maxClaimAmount`; `maxPerPeriodAmount` requires `perPeriod`.
8. **Posting Rule templates** are Handlebars-style: `lineDescriptionTemplate` (required, e.g. `"{employeeName} - {claimType}"`) and the optional `journalReferenceTemplate` for the parent journal header.
9. **Claim type create requires `expenseAccountResourceId`** (`422 CLAIM_TYPE_EXPENSE_ACCOUNT_REQUIRED`) even though the field reads as optional. Find an expense GL via `search_accounts`; `accountType` is a **display label** (`"Operating Expense"`, `"Direct Costs"`), NOT `"EXPENSE"` (which returns zero rows). Under an **INCLUSIVE** profile also set `taxProfileResourceId`, else the type's lines can't submit (see *Tax under an INCLUSIVE profile*, above).

## Search

Standard `{ filter, sort }` envelope (filter-only, no natural-language `query`). Sort keys: `resourceId`, `name`, `createdAt`, `updatedAt` (posting rules also sort by `isDefault`). Filterable fields mirror the key fields above (name = contains; ids = eq; amounts = gte/lte; flags = boolean).
