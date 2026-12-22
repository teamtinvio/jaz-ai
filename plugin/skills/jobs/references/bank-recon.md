# Bank Reconciliation

> Clear unreconciled bank statement entries by matching, creating, or flagging. Highest-leverage book-accuracy job in Jaz: clean cash means everything else has a fighting chance. Walk the steps below in order, calling the named platform tools directly.

## Tools this job uses

### Platform tools: discovery + auto-match
- **`list_bank_accounts()`** (step 1): pull all bank-type CoA accounts (it returns a flat array `[{...}]`, NOT the standard paginated `{ data, totalElements, totalPages }` shape; normalize before consuming).
- **`search_accounts(filter: {accountType: {eq: 'Bank Accounts'}})`** (step 1 alternative): same data via standard CoA-search envelope if downstream wants pagination.
- **`search_bank_records(accountResourceId: <id>, status: 'UNRECONCILED', startDate: <from>, endDate: <to>, limit: 200, sortBy: 'valueDate', sortOrder: 'ASC')`** (step 2): per-account work queue.
- **`search_bank_records(accountResourceId: <id>, status: 'POSSIBLE_DUPLICATE')`** (step 3): handle dups FIRST or you'll double-create reconciling them.
- **`view_auto_reconciliation(bankStatementEntryResourceIds: [<id>, ...], recommendationType: 'MAGIC_MATCH' | 'RECOMMENDATIONS' | 'MAGIC_RECONCILE_WITH_CASH_TRANSFER' | 'MAGIC_RECONCILE_WITH_BANK_RULE' | 'MAGIC_QUICK_RECONCILE' | 'MAGIC_RECONCILE_WITH_CASH_IN_OUT', bankAccountResourceId?: <id>, autoCommitMaxAmount?: <number>)`** (step 4): READ-ONLY auto-match suggestions. **Pick the group, not the whole world:** `RECOMMENDATIONS` returns every type except `MAGIC_MATCH` in one ranked call and is the cheaper request; `MAGIC_MATCH` scans open transactions across the account and is asked for on its own. The four specific values narrow to one type. There is no value that returns everything at once, so a two-sided sweep is two calls. `recommendationType` is a REQUEST selector only: `RECOMMENDATIONS` never comes back as a suggestion's own `recommendationType`, which is always a concrete type. **`bankStatementEntryResourceIds` is REQUIRED; this endpoint is per-entry and there is no account-wide mode.** Source the ids from `search_bank_records` with status `UNRECONCILED`. Pass `bankAccountResourceId` too: it is merged into each suggestion's `execute` args for `reconcile_magic_match`. Returns **execution-ready `suggestions[]`**: each carries `recommendedTool`, `execute` (ready-to-pass args), `confidenceTier`, and `autoCommitEligible`. This is the entry point for the auto-match decision gate (step 4a). `MAGIC_RECONCILE_WITH_CASH_IN_OUT` returns Learned-Predictions. Does NOT write. NOTE: cost tracks the entries you pass; batch large backlogs. On a 500, or no answer in time (25 s in chat and on hosted MCP, 55 s on stdio MCP, 60 s from the CLI, including its `mcp-call`), it degrades to `{degraded:true}` with a `reason` naming the wait; fall back to the cascade matcher (see error table).
- **`search_cashflow_transactions(filter: {organizationAccountResourceId: <bank-id>, totalAmount: {eq: <amt>}, valueDate: {between: [<-3d>, <+3d>]}})`** (step 5 manual match): search book-side transactions for the same amount within ±3 day window.

### Platform tools: execute reconciliation (NOT idempotent; see error table)
**Match to EXISTING (preferred, no duplicates):**
- **`reconcile_with_payments(bankStatementEntryResourceId, businessTransactionPayments: [{cashflowTransactionResourceId, transactionAmount}], matchedPayments?, matchedBatchPayments?, adjustment?)`**: **the primary match path.** Match a bank entry to an EXISTING open bill/invoice/payment; creates the payment AND reconciles in one call (no `pay_bill`/`pay_invoice` first). FX auto-resolved server-side; pass no rate. Sync.
- **`reconcile_match_to_transaction(bankAccountResourceId, bankStatementEntryResourceIds, cashflowTransactionResourceId, paymentAmount, transactionAmount?, currencySettings?, transactionFee?, transactionFeeCollected?)`**: SEVERAL bank entries (1-100, same account, all money in or all money out) against ONE existing open invoice, bill or credit note, e.g. instalments. One payment per entry, all or nothing; the document may stay partly open, and an amount over its open balance is refused. `paymentAmount` is gross in bank currency: the entries' sum, plus a fee charged or minus a fee collected on money in, minus a fee charged on money out. Cross-currency, or a bank account outside the base currency: add `transactionAmount` and `currencySettings` with a rate (`rateFunctionalToSource` or `exchangeToken`; no live rate is fetched). Sync.
- **`reconcile_magic_match(bankAccountResourceId, entries: [{workflowType:'MAGIC_MATCH', bankStatementEntryResourceId, matchedBusinessTransactions, recommendationId?} | {workflowType:'MAGIC_RECONCILE_WITH_CASH_IN_OUT', bankStatementEntryResourceId, learnedPredictionResourceId, predictedPayload, predictedPayloadSchemaVersion, retryToken?, recommendationId?}])`**: bulk-accept suggestions (max 500); learned-prediction fields pass through verbatim from the suggestion. Returns `{reconciled[], failed[]}` (either may be absent or empty); a non-empty `failed[]` is a partial success; a failed entry may still have posted, so re-read its line before any retry.
- **`reconcile_learned_prediction(bankStatementEntryResourceId, learnedPredictionResourceId, predictedPayload, predictedPayloadSchemaVersion, retryToken?, recommendationId?)`**: accept an ML learned-prediction (payload passed verbatim from a `MAGIC_RECONCILE_WITH_CASH_IN_OUT` suggestion).
- **`apply_bank_rule(actionShortcutResourceId, businessTransactionResourceIds)`**: rule-driven recon (async; returns jobId).
- **`quick_reconcile(bankAccountResourceId, journalsForReconciliation)`**: bulk async (max 500); returns jobId.

**CREATE new (only when no existing open transaction matches):**
- **`reconcile_invoice_receipt(...)`**: CREATE a new AR invoice + reconcile. ⚠️ To match an EXISTING invoice use `reconcile_with_payments` instead.
- **`reconcile_bill_receipt(...)`**: CREATE a new AP bill + reconcile. ⚠️ To match an EXISTING bill use `reconcile_with_payments` instead.
- **`reconcile_direct_cash_entry(...)`**: bank entry to a single cash-in / cash-out line (no source document).
- **`reconcile_cash_journal(...)`**: bank entry to a multi-line cash journal.
- **`reconcile_manual_journal(...)`**: bank entry to a manual journal.
- **`reconcile_cash_transfer(...)`**: inter-account transfer.

### Platform tools: create missing transactions
- **`create_transaction_from_document(...)`** (step 6 path B): OCR + autofill bill or invoice from receipt PDF/JPG (`businessTransactionType: 'BILL'` or `'INVOICE'`, with the file or a `sourceUrl`).
- **`create_cash_in(...)` / `create_cash_out(...)`** (step 6 path C): bank fees, interest, FX charges that have no source document.
- **`create_bank_rule(...)`** (preventive): build a rule for any recurring pattern you handled this run (subscription, rent, utility) so it auto-applies next time.

### Platform tools: verification
- **`generate_bank_reconciliation_summary(bankAccountResourceId, primarySnapshotStartDate, primarySnapshotEndDate)`** (step 7): per-account formal recon statement.
- **`generate_bank_reconciliation_details(bankAccountResourceId, primarySnapshotStartDate, primarySnapshotEndDate, filter: {valueDate: {range: [from, to]}})`** (step 7): line-level recon detail for audit pack.
- **`generate_bank_balance_summary(primarySnapshotDate)`** (step 8): book balance vs bank statement balance per account.

### Bulk auto-match cascade (no operation; you run it)
- **The 5-phase cascade matcher** (tolerance 0.01, date window 14 days, max group 5): no Jaz operation exposes it, so apply it yourself to the `search_bank_records` and `search_cashflow_transactions` rows (Phase 1 exact 1:1 hash join, Phase 2 fuzzy 1:1 greedy with weighted scoring, Phase 3 N:1, Phase 4 1:N, Phase 5 N:M). Returns matches sorted by confidence; feed each into the appropriate `reconcile_*` tool. See `bank-match.md` for the full algorithm.

### Cross-references
- Invoked by `month-end-close.md` step 3 (mandatory pre-close gate); loop over each of the org's bank accounts.
- Sibling job: `bank-match.md` (the cascade matcher algorithm + scoring weights). For an account with more than about 10 unreconciled items, the cascade matcher helps clear the backlog; without a local matcher, apply it in small batches.
- Payload shapes: each operation's own parameters (`describe_capabilities` with `namespace: 'reconciliations'`, `'bank_accounts'` or `'cash_entries'`; on the connector, `capabilities_read`). Watch: `list_bank_accounts` returns a flat array, the cash entries `accountResourceId` shape, the search `query` syntax, and reconciliation writes are NOT idempotent.

---

## Steps

Walk steps 1-8 below.

## Step 1: Discover bank accounts

For multi-org agents: invoke `list_bank_accounts()`. For each account: `{resourceId, name, currencyCode, openingBalance, currentBalance}`. Normalize the response: it can arrive as a flat array rather than a paginated envelope. Use `search_accounts(filter: {accountType: {eq: 'Bank Accounts'}})` if you also need full CoA metadata (parent group, etc.).

If `--account "DBS Current"` flag was passed: filter by `name == 'DBS Current'` first, then run the rest of the playbook on that account only.

## Step 2: Per-account work queue

For each bank account `B`:

```
search_bank_records(
  accountResourceId: B.resourceId,
  status: 'UNRECONCILED',
  startDate: '2025-01-01',
  endDate: '2025-01-31',
  limit: 200,
  sortBy: 'valueDate', sortOrder: 'ASC'
)
```

Omit `startDate`/`endDate` for full catch-up across all open periods. Paginate via `offset` if `totalElements > 200`. Each row: `{resourceId, valueDate, netAmount, extContactName, description, balance}`. `netAmount > 0` = cash-in; `< 0` = cash-out. `extContactName + description` are the highest-signal match clues.

Flag any item older than 60 days as red; surface to practitioner.

## Step 3: Handle duplicates FIRST

```
search_bank_records(accountResourceId: B.resourceId, status: 'POSSIBLE_DUPLICATE', limit: 200)
```

Two bank-feed entries with same `valueDate + netAmount + description` = system-flagged duplicate. Review each pair and ask the user to archive the duplicate in the Jaz app BEFORE running step 4 (no tool archives a bank record). Until it is archived, reconcile neither row of the pair: reconciling a duplicated row creates double cashflow entries.

Record the judgment per archived pair: `jot(kind: MATCH)` naming the kept entry, the archived entry, and the tie-breaker used.

## Step 4: Auto-match cascade

For accounts with more than about 10 unreconciled rows, the cascade matcher helps; without a local matcher, apply it in small batches (one short date range at a time). No Jaz operation runs it: pull the account's unreconciled rows (`search_bank_records`, status `UNRECONCILED`) and the open book side (`search_cashflow_transactions`), then apply the five phases in `bank-match.md` with tolerance 0.01, date window 14 days and max group 5. In the Jaz app, the same backlog is worked on the bank account's reconciliation screen.

Returns matches with confidence scores: `exact` (Phase 1 hash), `fuzzy-high` (Phase 2 weighted ≥ 0.85), `fuzzy-medium` (0.70-0.85), `nm-confident` (Phase 5). For each match returned, **prefer MATCH-EXISTING over CREATE-NEW** to avoid duplicating a bill/invoice the org already has:

| Match type | Tool to invoke |
|------------|----------------|
| **AP bill ↔ bank cash-out (MATCH EXISTING open bill)** | **`reconcile_with_payments(bankStatementEntryResourceId, businessTransactionPayments:[{cashflowTransactionResourceId, transactionAmount}])`** ← primary |
| **AR invoice ↔ bank cash-in (MATCH EXISTING open invoice)** | **`reconcile_with_payments(...)`** ← primary |
| Existing payment ↔ bank | `reconcile_with_payments(..., matchedPayments:[...])` |
| **Several bank entries ↔ ONE existing open invoice/bill/credit note (instalments, split payment)** | **`reconcile_match_to_transaction(bankAccountResourceId, bankStatementEntryResourceIds:[...], cashflowTransactionResourceId, paymentAmount)`** |
| Bulk accept magic suggestions | `reconcile_magic_match(bankAccountResourceId, entries:[...])` → `{reconciled[],failed[]}` |
| Learned-prediction (cash-in-out) | `reconcile_learned_prediction(...)` |
| AR invoice: CREATE NEW (no existing match) | `reconcile_invoice_receipt(...)` |
| AP bill: CREATE NEW (no existing match) | `reconcile_bill_receipt(...)` |
| Cash entry (single line, no document) ↔ bank | `reconcile_direct_cash_entry(...)` |
| Cash journal (multi-line) ↔ bank | `reconcile_cash_journal(...)` |
| Manual journal ↔ bank | `reconcile_manual_journal(...)` |
| Inter-account transfer | `reconcile_cash_transfer(...)` |
| Bulk same-shape (>5 items) | `quick_reconcile(...)` (async, returns jobId) |
| Bank rule applies | `apply_bank_rule(...)` (async) |

## Step 4a: Auto-match decision gate (the end-to-end driver)

Call `search_bank_records` (status `UNRECONCILED`) to get the entry ids, then `view_auto_reconciliation` with `bankStatementEntryResourceIds`. It returns execution-ready `suggestions[]`. On high-volume accounts the engine can 500 (OOM) or not answer in time, and the tool returns `{degraded:true}`; recover via the cascade matcher (Step 4, above), which doesn't hit this endpoint. Walk the suggestions:

- **`autoCommitEligible === true`** (high confidence, has an `execute` plan, under any amount cap, and for a learned prediction an `ACTIVE` `lifecycleStatus`) → **auto-commit**: call the suggestion's `recommendedTool` with its `execute` args. For many eligible matches, prefer ONE `reconcile_magic_match` call over looping `reconcile_with_payments`: one write instead of many. Neither is idempotent for a `MAGIC_MATCH` entry, so the safety rule below applies to both.
- **everything else** (medium/low tier, `recommendedTool` undefined, CREATE-NEW, amount over threshold, or a learned prediction that is not `ACTIVE`: `PROBATIONARY` is still learning, even at confidence 1.0) → **checkpoint**: surface to the user for confirmation, with the suggestion's `checkpointReason` (and, for a learned prediction or bank rule, the account, contact and tax it would post: `proposedPosting`). **The amount threshold is a HARD VETO over confidence**: a high-confidence but large match still checkpoints (pass `autoCommitMaxAmount` to enforce in code).
- **`{degraded:true}`** (500 or no answer in time) → fall back to the cascade matcher (Step 4, above).

**Safety (recon is NOT idempotent):** before EACH auto-commit, re-check `search_bank_records(status:'RECONCILED')` for that entry (guards a concurrent second agent; `reconcile_with_payments` has no client idempotency key). Enforce a per-run auto-commit cap; above it, checkpoint the remainder rather than firing hundreds of irreversible sequential writes.

## Step 4b: Match a bank entry to an existing open bill/invoice

When you have a specific open bill/invoice to match (e.g. from `search_cashflow_transactions`), pass its `cashflowTransactionResourceId` to `reconcile_with_payments`: one call creates the payment AND reconciles. **No `pay_bill`/`pay_invoice` first.** When several bank entries settle that one document (instalments, a payment split across bank lines), call `reconcile_match_to_transaction` once with all of their ids instead of `reconcile_with_payments` per entry: one call, all or nothing. Cross-currency (bank ccy ≠ bill ccy) is auto-resolved server-side: pass no rate; only the rare bill-ccy≠bank-ccy case needs explicit `paymentAmount` + `currencySettings`. On `TOTAL_RECONCILIATION_AMOUNT_MISMATCHED...`, put the delta into an `adjustment.cashAdjustmentEntries[]` leg (over/under-payment or FX write-off; the platform does NOT auto-post FX gain/loss) so the total equals the bank entry, then resend.

## Step 5: Manual match (residuals)

For unreconciled rows the cascade missed:

```
search_cashflow_transactions(
  filter: {
    organizationAccountResourceId: { eq: B.resourceId },
    totalAmount: { eq: 2500.00 },
    valueDate: { between: ['2025-01-08', '2025-01-22'] }
  },
  sortBy: 'valueDate', sortOrder: 'DESC',
  limit: 20
)
```

Widen `valueDate` ±7 days for bank processing delays. Match candidate found → invoke matching `reconcile_*` tool. Record the judgment: `jot(kind: MATCH)` naming the bank entry, the matched transaction, and the basis (amount, date window, contact).

## Step 6: Create missing transactions

For unreconciled rows that have no book-side counterpart yet:

**Path B, has document (PDF/JPG):**
```
create_transaction_from_document(
  businessTransactionType: 'BILL' | 'INVOICE',
  sourceUrl: <file URL>   // omit when the host attaches the file to the call
)
```
Magic does OCR + line item extraction + contact matching + CoA suggestion. Returns draft. Review, finalize via `finalize_bill` / `finalize_invoice`, then loop back to step 4 to reconcile.

**Path C, bank fees / interest / FX charges (no document):**
```
create_cash_out(
  reference: 'BANK-FEE-2025-01-15-001',
  valueDate: '2025-01-15',
  accountResourceId: <bank-account-id>,
  lines: [{
    accountResourceId: <Bank Charges expense GL>,
    amount: 25.00,
    description: 'Monthly service charge, Jan 2025'
  }]
)
```

`accountResourceId` at top level is the BANK account; `lines[]` carries the offset (expense / income). Cash lines take no `type`: the endpoint sets the direction.

For interest income: `create_cash_in(...)` with a line against `Interest Income`.

After creating, loop back to step 4 to reconcile.

**Preventive, build a bank rule:**
```
create_bank_rule(
  name: 'Monthly DBS Service Charge',
  appliesToReconciliationAccount: '<bank-account-uuid>',
  searchFilter: {
    version: 1,
    raw: 'description:service charge',
    parsed: {and: {description: {contains: 'service charge'}, netAmount: {inRange: [20, 30]}}}
  },
  configuration: {
    reconcileWithDirectCashEntry: {
      reference: 'AUTO-{{bankReference}}',
      amountAllocationType: 'PERCENTAGE',
      percentageAllocation: [{organizationAccountResourceId: '<Bank Charges uuid>', amount: 100}]
    }
  }
)
```
`searchFilter` is the WHEN side and is what makes the rule eligible for suggestion at all; a rule
without one is never offered by auto-reconciliation. `configuration` is the THEN side. Condition
fields: `description`, `extReference`, `extContactName`, `netAmount`, `valueDate`.
Next month's same charge auto-reconciles via `apply_bank_rule`.

**Path D, flag for investigation:** if no match and no source document, surface to the user with the `extContactName + description` and the `netAmount`. Common: personal transactions, refunds, intercompany unrecorded, bank-feed errors. Record the unresolved item so it carries forward.

## Step 7: Verify per account

```
search_bank_records(accountResourceId: B.resourceId, status: 'UNRECONCILED', limit: 1)
```

Target: zero rows OR all remaining are documented timing differences (outstanding cheques, deposits in transit clearing next period; practitioner annotates). Record the judgment: `jot(kind: SCOPE)` naming each residual accepted as a timing difference and why it clears next period.

```
generate_bank_reconciliation_summary(bankAccountResourceId: B.resourceId, primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-01-31')
generate_bank_reconciliation_details(bankAccountResourceId: B.resourceId, primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-01-31', filter: {valueDate: {range: ['2025-01-01', '2025-01-31']}})
```

Keep both the summary and the line-level detail per account; audit-prep step 7 will require them.

## Step 8: Cross-account verify

```
generate_bank_balance_summary(primarySnapshotDate: '2025-01-31')
```

Per account: `bookBalance == bankStatementBalance ± documentedTimingDifference`. Discrepancy = unreconciled item missed → loop back to step 2 for that account.

---

## Common error classes and recovery

| Source | Error | Recovery |
|--------|-------|----------|
| `view_auto_reconciliation` | 500, or no answer in time (25 s chat/hosted MCP, 55 s stdio MCP, 60 s CLI), on a high-volume account → returns `{degraded:true}` | Documented OOM quirk on accounts with thousands of unreconciled rows. The tool degrades (doesn't throw): scope per-period (`startDate`/`endDate`) OR fall back to the cascade matcher (Step 4). |
| `view_auto_reconciliation` | 404 → returns `{notSupported:true}` | Endpoint not enabled for the org's plan tier. Use cascade matcher only. |
| `quick_reconcile` | PARTIAL_SUCCESS jobId | Async result. Poll `search_background_jobs(filter: {resourceId: {eq: <jobId>}})` until terminal. Read `data[0].errorDetails[]` for per-row failures; loop back to step 4 for the failed rows. |
| `quick_reconcile` / `reconcile_*` | (any), NOT idempotent | On 500 / network error, do NOT retry. Confirm reconciled state via `view_auto_reconciliation` OR `search_bank_records(status: 'RECONCILED')` first. |
| `reconcile_with_payments` | (any 5xx/network), NOT idempotent, **no client key** | A blind retry **double-creates a payment**. ALWAYS re-check `search_bank_records(status:'RECONCILED')` for the entry before retrying. (`reconcile_magic_match` is NOT idempotent for `MAGIC_MATCH` entries either; a learned-prediction accept, single or in a batch, is keyed on entry + prediction + `retryToken`.) |
| `reconcile_magic_match` | 200 with non-empty `failed[]` | PARTIAL success: `reconciled[]` succeeded, `failed[]` carries per-entry `errorCode`. Surface failures. A failed entry may still have posted, so re-read each line's state before retrying it. **All-fail** = a 422 error, not a 200; entries may still have posted: hard stop, surface, re-read the lines. Never resubmit a `MAGIC_MATCH` entry whose outcome you did not see: re-read its line state first. |
| `reconcile_learned_prediction` | error (stale/invalid `predictedPayload`) | Do NOT retry the same opaque payload. Fall back to `reconcile_with_payments` or manual match. `retryToken` forces a fresh journal on an intentional edit-retry; omit for idempotent replay. |
| `reconcile_match_to_transaction` | 422 `Allocation exceeds the outstanding balance of the transaction` | The records total more than the document still owes; nothing was written. Ask the user how to treat the excess (an overpayment, another document) instead of shrinking amounts to fit. |
| `reconcile_match_to_transaction` | other 4xx on amounts or entries | Nothing was written (all or nothing). Check that every entry is unreconciled, on the same account and in the same direction, that `paymentAmount` equals the entries' sum adjusted for fees, and that `transactionAmount` does not exceed the document's open balance. A retry after success is refused because the entries are already reconciled; after a lost answer, read the entries (`search_bank_records`) before resending. |
| `reconcile_with_payments` | 422 `TOTAL_RECONCILIATION_AMOUNT_MISMATCHED...` | Payments + adjustments ≠ bank entry amount. Add the delta as an `adjustment.cashAdjustmentEntries[]` leg (over/under-payment or FX write-off) so the total matches, then resend. |
| `reconcile_with_payments` | 422 `...does not exist` / invalid status | The BT isn't an open bill/invoice (wrong id, already paid, or draft). Re-fetch via `search_cashflow_transactions`; finalize if draft. |
| `reconcile_invoice_receipt` | 422 `invoice_status_invalid` | Matched invoice still DRAFT. `finalize_invoice(resourceId: <id>)` first. |
| `reconcile_invoice_receipt` | 422 `amount_mismatch` | Bank amount ≠ invoice balance. Either partial payment (post via `pay_invoice` with partial amount, then reconcile), or wrong match (revisit step 4/5). |
| `apply_bank_rule` | 422 `rule_action_unsupported` | Rule's configured action doesn't match the bank entry shape (e.g., rule expects positive amount, entry is negative). Edit the rule via `update_bank_rule`. |
| `create_cash_out` | 422 `lock_date_violated` | `valueDate` in locked period. Lift lock via `update_account` lockDate, post, re-lock. |
| Step 7 `unreconciledCount > 0` after step 6 | (residual misses) | Surface to the user with categorized residual ("3 bank charges to expense via path C, 1 unidentified deposit pending client query"). Record the residuals. Do NOT progress the month-end close with open items. |

---

## Tips

- **Weekly cadence beats monthly catch-up.** Monday-morning 15-min recon vs end-of-month 3-hour scramble. Bank rules + the cascade matcher clear short queues much faster.
- **Bank rules are the highest-ROI investment.** Every recurring transaction (rent, subscription, utility) handled this run = a one-line `create_bank_rule` away from never seeing it again.
- **Aspire + Airwallex direct feeds eliminate CSV imports.** No file step before step 2.
- **Common bank-fee account suggestions:** `Bank Charges` / `Bank Fees` (Operating Expense), `Interest Expense` (for overdraft / loan interest paid to bank), `Interest Income` (savings / deposits), `Foreign Exchange Gain/Loss` (for FX conversion spreads).

---

## Cross-references

- `month-end-close.md` step 3: invoked for every bank account as a mandatory pre-close gate.
- `quarter-end-close.md`: same recon job scoped to the quarter; F5 Box-1 cash receipts must reconcile against bank cash-in totals.
- `audit-prep.md` step 7: the final pre-FYE recon output feeds the audit pack (NON-NEGOTIABLE deliverable: `unreconciledCount == 0` per account).
- `bank-match.md`: the cascade matcher algorithm.
