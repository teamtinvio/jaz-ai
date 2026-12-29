# Building Blocks for Jobs

> Shared concepts every job uses. Names of platform tools + Jaz primitives + the register-or-compute-then-post flow. Read this before any per-job reference.

## Accounting periods

Jaz uses a **financial year** (FY) that may not match calendar year. The org's financial-year-end (`MM-DD`) determines period boundaries. Confirm it with the user before deriving period boundaries.

| Format | Pattern | Example |
|--------|---------|---------|
| Month | `YYYY-MM` | `2025-01` = January 2025 |
| Quarter | `YYYY-QN` | `2025-Q1` = Jan-Mar 2025 (cal-year org) |
| Year | `YYYY` | `2025` = FY 2025 |

Period derivation:
- Calendar-year org (FY-end `12-31`): `2025-Q1` = `2025-01-01` to `2025-03-31`.
- June FY org (FY-end `06-30`): `2025-Q1` = `2024-07-01` to `2024-09-30` (FY2025 starts Jul 2024).

**Period boundaries matter for:**
- `search_*` filters: `{valueDate: {between: [<period-start>, <period-end>]}}` (transaction dates are always `valueDate`).
- Reports: each tool names its own dates: `endDate` (trial balance, aged AR/AP, cash balance), `snapshotDate` (balance sheet), `startDate` + `endDate` (P&L, cashflow, general ledger, VAT ledger), `primarySnapshotStartDate` + `primarySnapshotEndDate` (FA summary/recon, equity movement, bank recon), `primarySnapshotDate` (bank balance summary).
- Lock dates: `update_account` lockDate sets the close marker.

## Lock dates

```
update_account(resourceId: <CoA root>, lockDate: '2025-01-31')
```

Per CoA-root: locks ALL transactions whose `valueDate <= lockDate`. Move forward only. Backward = reopens prior periods (do this only for AJEs and re-lock immediately).

Per-account locks (rare): set `lockDate` on a specific bank account or controlled account. Used after bank-recon to prevent retroactive entries against that account.

## Period verification pattern

Run after every period close:

```
generate_trial_balance(endDate: <period-end>)
generate_profit_and_loss(startDate: <period-start>, endDate: <period-end>)
generate_balance_sheet(snapshotDate: <period-end>)
```

Standard assertions:
- TB: `Debits == Credits` (always; if not, system bug).
- BS: `Total Assets == Total Liabilities + Total Equity`.
- TB AR == `generate_aged_receivables(endDate)` total.
- TB AP == `generate_aged_payables(endDate)` total.
- TB Cash == `generate_bank_balance_summary(primarySnapshotDate)` per-bank total (via `bank-recon.md`).

## Scheduled entries: register first, otherwise compute and post

Jaz has no offline calculator. A schedule comes from one of two places.

### 1. A register, which posts its own entries

When the item belongs in a register, keep it there: the register books every period itself, and a close step only verifies what it posted. Preview before saving; nothing a preview returns is posted.

| Item | Register operations | Preview (saves nothing) | Verify at period end |
|------|---------------------|-------------------------|----------------------|
| Fixed assets, straight-line | `create_fixed_asset` (from a bill or journal line), `transfer_fixed_asset` (bought before Jaz) | none needed | `get_fixed_asset_totals`, `get_fixed_asset_schedule`, `generate_fixed_assets_summary`, `generate_fixed_assets_reconciliation_summary` |
| Fixed assets, any other pattern (declining balance, units of use) | same, with `depreciationMethod: 'CUSTOM_SCHEDULE'` and `customSchedule` month ranges | `preview_fixed_asset_custom_schedule` (save only when `FULLY_SCHEDULED`) | same |
| Disposal of a registered asset | `mark_fixed_asset_sold`, `discard_fixed_asset` (each books the disposal and final depreciation itself) | `calculate_fixed_asset_disposal` | `get_fixed_asset_disposal_totals` |
| Prepaid expenses, deferred revenue | `create_deferral` from the posted bill, invoice or journal lines (`search_deferral_eligible_lines`) | `preview_deferral_custom_schedule` (uneven releases only) | `get_deferral_totals` (once per `category`), `generate_deferrals_summary`, `generate_deferrals_reconciliation_summary` |
| Leases (IFRS 16), hire purchase | `create_lease` (`typeCode: 'HIRE_PURCHASE'` for hire purchase); exits with `terminate_lease` | `preview_lease_rent_schedule` (checks the rent ranges against the term; the liability needs a saved draft lease), `calculate_lease_flat_rate` (hire purchase flat rate), `calculate_lease_termination` | `get_lease_totals`, `get_lease_schedule`, `generate_leases_summary`, `generate_leases_reconciliation_summary` |
| Loans (term and on-demand) | `create_loan`; every later change is a `loan_events` operation (`record_loan_drawdown`, `prepay_loan`, `change_loan_rate`, `settle_loan`, `reclassify_loan_as_current`, ...) | `preview_loan_schedule`; `preview: true` on each event that has a calculate step (not `refinance_loan`, `reclassify_loan_as_current` or `undo_loan_event`); `calculate_loan_opening_balance` after a missed or partial payment | `get_loan_totals`, `get_loan_schedule`, `generate_loans_roll_forward`, `generate_loans_reconciliation_summary` |

Registers never post cash. Rent, loan drawdowns and installments, and the bill or invoice behind a deferral are the user's own entries, coded to the accounts the register names (rent to the current lease liability, each loan installment in full to the current loan liability). A reconciliation summary that shows a difference almost always means one of those entries is missing, late or coded elsewhere.

Not in any register: fixed deposits and loans the company gives, foreign-currency loans, revolving credit. Those use route 2. If a register refuses (403, the module is not on the organization's plan), tell the user and offer route 2 with manual journals; never switch to it unasked.

**Depreciation that is not straight-line goes in the register as a custom schedule.** Work out the charge per year, spread each year evenly over its months, and send the ranges:

- Double declining balance: rate = 2 / useful life in years (150% declining balance: 1.5 / life). Year charge = opening net book value × rate, never taking net book value below the residual value. From the year where straight-line over the remaining life (remaining depreciable amount / remaining years) is higher, use that instead.
- Each year becomes one range: `{fromPeriod, toPeriod, amount: <year charge / 12>}`, rounded to 2 dp. `amount` is charged every month of its range, so a range adds amount × its months. The ranges must add up to the depreciable value (cost less residual): take the cumulative rounding difference off the last month of the last year and give it a final one-month range of its own (that month's amount plus the difference).
- Check with `preview_fixed_asset_custom_schedule(depreciableValueAmount, depreciationStartDate, effectiveLife, customSchedule)` and save only when its status is `FULLY_SCHEDULED`.

### 2. Everything else: compute the figure, then post it

ECL, IAS 37 provisions and their unwinding, accrued expenses, leave and bonus accruals, dividends, fixed-deposit interest, loans outside the register and the FX revaluation check have no operation that computes them. Work the figure out yourself with the method below, show the user the working line by line, and post only after they agree:

| Item | Method |
|------|--------|
| ECL (IFRS 9 simplified) | Required allowance = Σ (aging-bucket balance × the org's loss rate for that bucket). Adjustment = required − the TB balance of Allowance for Doubtful Debts. Above 0: Dr Bad Debt Expense / Cr Allowance; below 0: the reverse. |
| IAS 37 provision | Initial carrying amount = expected outflow / (1 + r/12)^n, with r the annual pre-tax discount rate and n the months to settlement. Each month's unwinding = opening carrying amount × r/12 (Dr Finance Cost / Cr Provision); the last month takes the rounding so the carrying amount reaches the expected outflow. |
| Accrued expense | Amount per the accrual's estimation method. Accrual at period end (Dr Expense / Cr Accrued Liabilities) and its reversal on the first day of the next period. |
| Leave accrual | Monthly = headcount × leave days per year × average daily rate / 12, rounded to 2 dp; the last month of the year takes the rounding. |
| Bonus accrual | Estimated full-year bonus × months elapsed / 12, less what is already accrued. |
| Dividend | Declaration: Dr Retained Earnings / Cr Dividends Payable for the gross amount. Withholding = gross × withholding rate; cash paid = gross − withholding. |
| Loan given, foreign-currency loan, revolving credit | Each month: interest = opening balance × monthly rate (annual rate / 12); principal = installment − interest; closing balance = opening balance − principal. Revolving credit has no fixed installment: interest is the month's average drawn balance × monthly rate, and the balance moves with each drawdown and repayment. Post one journal a month for the interest (loan taken: Dr Interest Expense / Cr Loan Payable; loan given: Dr Loan Receivable / Cr Interest Income); each installment is the user's own cash entry against the loan account. At year end, current portion = the principal due in the next 12 months (`year-end-close.md` Y6). |
| Fixed deposit interest | Simple: principal × annual rate × days / 365 for the period. Compounding monthly: principal × ((1 + r/12)^n − 1) to date. Accrue monthly (Dr Accrued Interest Receivable / Cr Interest Income); at maturity the cash-in clears principal and accrued interest. |
| FX revaluation (check only) | For each foreign-currency balance: value at closing rate − value at book rate, in the base currency. A `list_currency_rates` rate is functional-to-source, so base value = foreign amount / rate; an everyday "1 USD = 1.35 SGD" quote multiplies. Jaz posts revaluation itself: never post this figure. |

Then group and post:

```
list_capsule_types()
create_capsule(capsuleTypeResourceId: <type id>, title: <what the schedule is, e.g. 'ECL Provision FY2025'>)
create_journal(valueDate: <period-end>, autoReference: true, journalEntries: [<lines from your working>], capsuleResourceId: <capsule id>)
```

1. **Capsule:** `list_capsule_types`, match the type by name (see Capsule conventions below), then `create_capsule`. If the type is missing, `create_capsule_type(displayName: <type name>)` first.
2. **Post** each entry with `create_journal`, `create_cash_in` or `create_cash_out`, each with `capsuleResourceId`. Resolve every account in your working to the org's own account with `search_accounts` and confirm the mapping with the user before posting. A cash entry can only carry lines on the side opposite the bank: when a cash step has another line on the bank's side (for example withholding tax), post the net cash entry and a separate journal for that line. A fixed amount repeating every period can be one `create_scheduled_journal` instead of N journals.
3. Round every line to 2 dp and let the last period absorb the difference, so the schedule adds up to the total exactly.

## Future-dated DRAFT journal pattern

When a schedule was posted up front as future-dated DRAFT journals (creates default to draft), each close finalizes the current period's journal:

```
search_journals(filter: {valueDate: {between: [<period-start>, <period-end>]}, status: {eq: 'DRAFT'}})
update_journal(resourceId: <this period's journal>, saveAsDraft: false)
```

For Jaz-scheduler-driven recurrences (`create_scheduled_journal`, `create_scheduled_invoice`, `create_scheduled_bill`, subscriptions): scheduler templates auto-fire and create new ACTIVE entries each period, so there is nothing to finalize.

## Capsule conventions

Every schedule you compute and post yourself (route 2 above) goes into a capsule. Search across capsules for cross-cutting reporting:

```
search_capsules(filter: {status: {eq: 'ACTIVE'}})
```

Capsule types used by jobs for computed schedules:
- `Accrued Expenses`: accrued expenses (also bonus accruals)
- `Provisions`: IAS 37 provisions and their unwinding
- `ECL Provision`: IFRS 9 simplified ECL
- `Employee Benefits`: leave accrual + bonus
- `Dividends`: declaration, payment, withholding
- `Fixed Deposit`: fixed-deposit interest accruals
- `Intercompany`: manual
- `Capital Projects`: manual (CWIP-to-FA)
- `M&A` / `Restructuring` / `Insurance Claim` / `Bad Debt Write-off` / `Investments`: manual

Older books may also hold `Prepaid Expenses`, `Deferred Revenue`, `Loan Repayment`, `Lease Accounting`, `Hire Purchase`, `Depreciation` or `Asset Disposal` capsules: schedules posted as journals before the item was kept in its register, or because the register was not available. Finalize what they already hold at each close; set up anything new in the register.

Group GL by capsule for the auditor:
```
generate_general_ledger(startDate: <period-start>, endDate: <period-end>, groupBy: 'CAPSULE')   # the ledger grouped by capsule
get_capsule(resourceId)   # returns totalTransactions (a COUNT), not the transactions
```

## Platform tools every job uses

| Tool | Job usage |
|------|-----------|
| `generate_trial_balance` | Verification, every job |
| `generate_balance_sheet` | Verification |
| `generate_profit_and_loss` | Verification + period analysis |
| `generate_aged_receivables` / `generate_aged_payables` | Aging-aware jobs (credit-control, payment-run, audit-prep) |
| `generate_bank_reconciliation_summary` / `generate_bank_reconciliation_details` | Bank-recon, audit-prep |
| `generate_vat_ledger` | GST/VAT, quarter-end Q1 |
| `generate_general_ledger` | Investigation + audit-prep |
| `generate_fixed_assets_summary` / `generate_fixed_assets_reconciliation_summary` | FA review, year-end |
| `search_journals` / `search_invoices` / `search_bills` | Discovery + filter, every job |
| `get_fixed_asset_totals` / `get_deferral_totals` / `get_lease_totals` / `get_loan_totals` | Register balances as at the period end, every close |
| `generate_deferrals_reconciliation_summary` / `generate_leases_reconciliation_summary` / `generate_loans_reconciliation_summary` | Register vs general ledger: a difference names a missing or mis-coded entry |
| `search_capsules` | Capsule lifecycle discovery |
| `bulk_finalize_drafts` / `bulk_update_journals` | Monthly-close + every job that finalizes DRAFTs (journals go through `bulk_update_journals`) |
| `update_account` lockDate | Period close |

## Job sequencing

Period-close jobs layer on each other; the ad-hoc jobs slot into the period close or run on demand:

| Job | Builds on / invokes |
|-----|---------------------|
| `month-end-close` | foundation: bank-recon (step 3), late-bill capture (`create_transaction_from_document`), per-schedule finalize (accruals, prepaid, deferred, depreciation, loan) |
| `quarter-end-close` | month-end-close ×3 + GST/VAT filing, ECL review, bonus true-up, intercompany recon, provision unwinding |
| `year-end-close` | quarter-end-close ×4 + FA reconciliation, true-ups, dividends, retained-earnings rollover; hands off to audit-prep |
| `audit-prep` | runs after year-end-close; consumes fa-review, supplier-recon (majors), bank-recon outputs; its pack goes to the tax agent |
| `gst-vat-filing` | the canonical Q1 detail of quarter-end-close |
| `payment-run` / `credit-control` / `supplier-recon` | ad-hoc AP / AR / supplier maintenance; run on demand or inside the period close |

Each job's per-row loops (per bank account, per recurring accrual, per fixed asset) and the org-specific values it needs (FY-end, materiality threshold, CoA mapping, recurring accruals, bank accounts) come from the org's setup in Jaz and from the user. Confirm these with the user when they aren't already on file; never assume.

## Multi-org work (intercompany / multi-entity)

Each entity is a separate Jaz org. Multi-org operations (intercompany, consolidation, transfer-pricing) must pin the org **explicitly per call** with `org_id` (from `list_organizations`), never via ambient session / `--org` alias / `JAZ_API_KEY` env state:

1. Confirm Entity A via `get_organization(org_id: <Entity A org>)`, then run Entity A's legs with `org_id: <Entity A org>`.
2. Confirm Entity B via `get_organization(org_id: <Entity B org>)`, then run the mirror legs with `org_id: <Entity B org>`.

Every leg carries its own explicit `org_id`: a wrong "active" org silently posts to the wrong tenant and corrupts both books.

### Intercompany

Entity A charges Entity B; nothing is computed, each leg posts in its own org:

1. **Capsules:** one `Intercompany` capsule in each org (`list_capsule_types` + `create_capsule`), both titled with the same arrangement reference (e.g. `IC-MGMT-2025-Q1`).
2. **Entity A:** `create_invoice` to Entity B (a customer in A's contacts), the line on A's intercompany revenue account, with `capsuleResourceId`.
3. **Entity B:** `create_bill` from Entity A (a supplier in B's contacts) for the same amount, `valueDate`, reference and transaction currency, the line on B's intercompany expense account.
4. **Settle:** in cash, `pay_bill` in B and `pay_invoice` in A with the same bank reference. When both entities charge each other, each org holds a receivable and a payable, and netting must clear both for the netted amount: in each org, apply a customer credit note to the receivable (`create_customer_credit_note` + `apply_credits_to_invoice`) and a supplier credit note to the payable (`create_supplier_credit_note` + `apply_credits_to_bill`), both coded to one IC clearing account, which nets to zero. Balances kept by journal on dedicated IC accounts net with one journal in each org (Dr IC Payable / Cr IC Receivable). A long-term balance kept as a loan is a loan the company gives on one side (route 2 above) and a `create_loan` on the other.
5. **Reconcile each period:** A's receivable from B equals B's payable to A, compared in the transaction currency (each entity translates to its own base currency). Invoices and bills post to the receivable and payable control accounts with every other customer and supplier, so read that contact's balance: its row in `generate_aged_receivables(endDate)` in A and `generate_aged_payables(endDate)` in B, or the open totals from `search_invoices(contactId, status: 'UNPAID,PARTIALLY_PAID')` in A and `search_bills(contactId, status: 'UNPAID,PARTIALLY_PAID')` in B. Invoices and bills cannot be filtered by capsule, so compare line by line with `search_invoices(contactId, startDate, endDate)` and `search_bills(contactId, startDate, endDate)`. Only balances journaled to a dedicated IC account reconcile on the ledger: `generate_general_ledger(startDate, endDate, accountResourceIds: [<IC Receivable>])` in A and the same for IC Payable in B.

| Difference | Usual cause | Fix |
|------------|-------------|-----|
| Entry in the wrong org | `org_id` not pinned on the leg | Delete it in the wrong org at once; confirm the org with `get_organization`, then post it again with that `org_id` |
| Receivable and payable differ | One side posted in the next period, or one leg not posted | Timing clears next period; post the missing leg |
| Differ only in base currency | One side booked in another currency | Agree the transaction-currency amount on both sides |

## Error handling conventions across jobs

| Severity | Behavior |
|----------|----------|
| 422 expected (per documented contract) | Per-source recovery in the per-job error table; surface specific fix path |
| 422 unexpected | Halt; surface to the user with the raw error message |
| 500 | On a create or change, look the record up first: it may have gone through. A read: retry once with 5s backoff; on second 500 surface "escalate to support with `requestId`" |
| 404 (resource gone) | Stale resource id (e.g., a cached `bank_account` resourceId). Re-resolve via search; surface |
| Async PARTIAL_SUCCESS | Read `data[0].errorDetails[]`; loop back to re-execute failed rows only |
| NOT idempotent on retry | Confirm state via search before retrying |

---

## Cross-references

- Each operation's own parameters and their gotchas: `describe_capabilities` with the operation's namespace (on the connector, `capabilities_read`).

### Filter limits on capsules and journals (measured 2026-09-07)

Two things these playbooks used to instruct are **not supported by the search filters**, and an
undeclared filter field is REJECTED, not ignored: the call returns a 400 rather than a wider result.

**Capsules cannot be filtered by type.** `CapsuleFilter` declares only `and`, `description`,
`endDate`, `or`, `resourceId`, `startDate`, `status`, `title`. Fetch with the filters that exist and
narrow client-side on the row: `type` is the flat string, `capsuleType` is an OBJECT
(`{name, displayName, resourceId, status, ...}`). Match on `type` or `capsuleType.name`, and expect
BOTH casings: the same field carries `Prepaid Expenses` on one row and `TAX_PAYMENT` on another, so
compare case-insensitively with separators normalized rather than testing equality against a label.

**Journals cannot be filtered by capsule or by fixed asset.** `JournalFilter` declares `and`,
`andGroup`, `contact`, `createdAt`, `creator`, `internalNotes`, `or`, `orGroup`, `reference`,
`resourceId`, `status`, `tags`, `templateType`, `type`, `updatedAt`, `valueDate`; no
`capsuleResourceId`, no `fixedAssetResourceId`. There is no reverse route either: a capsule exposes
only `totalTransactions` (a count), and no `/capsules/{id}/journals` endpoint exists. Narrow with
the declared fields (`valueDate`, `status`, `type`, `templateType`, `tags`, `reference`) and report the capsule
and its `totalTransactions` count and let the practitioner identify the journals. `get_journal` does
return the link per journal as `capsule: {resourceId, type, title}`, so a candidate can be checked
one at a time. When you post a schedule yourself, give its journals a shared `reference` prefix or
tag so the next close can find them. Note `tags` is PLURAL; `tag` is rejected.

**Capsules cannot be filtered by date either.** `startDate` and `endDate` are declared on
`CapsuleFilter` and pass validation, but every form measured on 2026-09-07 (`{gte}`, `{between}`,
and `{gte}` paired with `{lte}`) answers `500 Internal Server Error`. Filter on `status`/`title`
and narrow dates on the rows.
