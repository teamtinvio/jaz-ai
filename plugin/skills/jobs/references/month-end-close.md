# Month-End Close

> The foundational close cadence: every quarter-end and year-end builds on it. For an SMB, 1-3 days depending on transaction volume. Walk the phases below in order, calling the named platform tools directly.

## Tools and registers this job uses

### Platform tools: pre-close gates
- **`search_invoices(filter: {valueDate: {between: [<period-start>, <period-end>]}}, sortBy: 'valueDate', sortOrder: 'ASC', limit: 200)`**: step 1: confirm sales invoices entered. Paginate via `offset`.
- **`search_bills(filter: {valueDate: {between: [<period-start>, <period-end>]}}, ...)`**: step 2: confirm purchase bills entered.
- **`search_bank_records(accountResourceId: <id>, status: 'UNRECONCILED', startDate: <from>, endDate: <to>)`**: step 3: pull unreconciled bank statement entries per account.
- **`generate_aged_receivables(endDate: <date>)` / `generate_aged_payables(endDate: <date>)`**: steps 4-5: aging reports tied to TB AR / AP balances.

### Platform tools: accruals + valuations
Registers post their own entries; a close only verifies them. Every other figure is computed by you with the method in `building-blocks.md` § Scheduled entries, shown to the user, then posted with `list_capsule_types` + `create_capsule` and one `create_journal` / `create_cash_in` / `create_cash_out` per entry with `capsuleResourceId`.

- **Accrued expenses** (computed): step 6: per recurring accrual whose last posting predates the period end.
- **`deferrals` register**: steps 7-8: `get_deferral_totals(category, endDate)` + `generate_deferrals_reconciliation_summary`; new prepaid or deferred revenue: `create_deferral` from the posted lines.
- **`fixed_assets` register**: step 9: straight-line and custom-schedule (declining balance) assets depreciate themselves; verify with `generate_fixed_assets_summary`.
- **Leave accrual** (computed): step 10: the same amount repeats, so one `create_scheduled_journal` covers the year.
- **`loans` register**: step 11: `get_loan_totals` + `generate_loans_reconciliation_summary`; a new loan: `preview_loan_schedule`, then `create_loan`.
- **FX revaluation**: step 12: **Jaz auto-handles**. Your own figure is a check only; do NOT post it (would double-post).
- **ECL** (computed): step 13: top-up bad-debt provision based on `generate_aged_receivables` buckets.

### Platform tools: reconciliation execution
- **`view_auto_reconciliation(bankStatementEntryResourceIds: [<id>, ...])`**: step 3: READ-ONLY suggestions (does NOT write). Per-entry only; source ids from `search_bank_records` (status `UNRECONCILED`).
- **`apply_bank_rule(...)`**: step 3: rule-driven recon.
- **`quick_reconcile(...)` / `reconcile_direct_cash_entry(...)` / `reconcile_cash_journal(...)` / `reconcile_manual_journal(...)` / `reconcile_cash_transfer(...)` / `reconcile_invoice_receipt(...)` / `reconcile_bill_receipt(...)`**: step 3: per matched pair from the cascade.

### Platform tools: verification + close
- **`generate_trial_balance(endDate: <date>)`**: step 14: master reconciliation.
- **`generate_profit_and_loss(startDate, endDate)`**: step 15.
- **`generate_balance_sheet(snapshotDate)`**: step 16.
- **`search_journals(filter: {status: {eq: 'DRAFT'}, valueDate: {between: [<period-start>, <period-end>]}})`**: step 17: gate on zero drafts.
- **`bulk_update_journals(items: [{resourceId: <id>, saveAsDraft: false}, ...])`**: step 17: clear residual drafts before lock.
- **`update_account(resourceId: <CoA root>, lockDate: <period-end>)`**: step 18: lock the period.

### Platform tools: register checks (read-only)
- **`get_deferral_totals(category: 'PREPAID_EXPENSE' | 'DEFERRED_REVENUE', endDate)`** and **`generate_deferrals_reconciliation_summary(primarySnapshotStartDate, primarySnapshotEndDate)`**: steps 7-8.
- **`generate_fixed_assets_summary(primarySnapshotStartDate, primarySnapshotEndDate, groupBy)`** and **`get_fixed_asset_totals(endDate)`**: step 9.
- **`get_loan_totals(endDate)`** and **`generate_loans_reconciliation_summary(primarySnapshotStartDate, primarySnapshotEndDate)`**: step 11.
- **`get_lease_totals(endDate)`** and **`generate_leases_reconciliation_summary(primarySnapshotStartDate, primarySnapshotEndDate)`**: step 11, for leases.

### Cross-references
- Org inputs this job needs (confirm with the user when not already on file): the list of recurring accruals, the bank accounts, the materiality threshold, the CoA mapping, the base currency, and whether the org is multi-currency.
- Sibling jobs: `bank-recon.md` (step 3 detail), `payment-run.md` (typically run separately mid-month), `quarter-end-close.md` / `year-end-close.md` (additive on top of this base).
- Figures you compute: accrued expenses, leave accrual + bonus (employee accruals), the FX revaluation check, ECL. Registers: `deferrals`, `fixed_assets`, `loans`, `leases`. Methods and register operations: `building-blocks.md` § Scheduled entries.
- Payload shapes: each operation's own parameters (`describe_capabilities` with its namespace; on the connector, `capabilities_read`). Watch: `valueDate` not issueDate, `saveAsDraft` defaults to true on creates, `list_bank_accounts` returns a flat array, the `currency` object shape, `endDate` for AR/AP point-in-time reports, and reconciliation writes are NOT idempotent.

---

## Phase sequence

This playbook runs 5 phases for the period: pre-close gates → accruals & adjustments → valuations → verification → lock. Walk them in order, calling the platform tools named in each step.

## Phase 1: Pre-close gates

### Step 1: Verify sales invoices entered

```
search_invoices(filter: {valueDate: {between: ['2025-01-01', '2025-01-31']}}, sortBy: 'valueDate', sortOrder: 'ASC', limit: 200)
```

Compare count + sum against POS / sales register. Missing invoices = understated revenue. Paginate via `offset` if `totalElements > 200`.

### Step 2: Verify bills entered (most common SMB gap)

```
search_bills(filter: {valueDate: {between: ['2025-01-01', '2025-01-31']}}, sortBy: 'valueDate', sortOrder: 'ASC', limit: 200)
```

Cross-reference against email + supplier portals + physical mail. Late bills = missed expenses = overstated profit. For PDFs in hand: `create_transaction_from_document` with the file and `businessTransactionType: 'BILL'` (Jaz Magic OCR + autofill) to generate the bill draft.

### Step 3: Bank reconciliation

For each bank account:

1. If you don't already have the account's resourceId: `list_bank_accounts()`, match by `name + currency`, confirm with the user.
2. `search_bank_records(accountResourceId: <bank account resourceId>, status: 'UNRECONCILED', startDate: '2025-01-01', endDate: '2025-01-31', limit: 200, sortBy: 'valueDate', sortOrder: 'ASC')`.
3. If results: drive the 5-phase cascade matcher (Step 4 in `bank-recon.md`, algorithm in `bank-match.md`; tolerance 0.01, date window 14 days). For each match, invoke the matching `reconcile_*` tool.
4. `view_auto_reconciliation(bankStatementEntryResourceIds: [<id>, ...], recommendationType: 'MAGIC_MATCH')`: READ-ONLY suggestions for residuals (per-entry; get ids from `search_bank_records`, status `UNRECONCILED`); commit via `quick_reconcile` / `apply_bank_rule` / per-entry `reconcile_*`.
5. `generate_bank_reconciliation_summary(bankAccountResourceId: <id>, primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-01-31')`. Confirm `unreconciledCount == 0` OR document the residuals for the period and surface to the user.

Full detail in `bank-recon.md`. NOT idempotent; see error table.

### Steps 4-5: AR / AP aging

```
generate_aged_receivables(endDate: '2025-01-31')
generate_aged_payables(endDate: '2025-01-31')
```

Use `endDate` (point-in-time, not period-range). Assert: aging totals match `generate_trial_balance` AR/AP lines within the org's materiality threshold. Flag > 60d for credit-control / payment-priority. Disputed bills exit the active aging; annotate for the user.

## Phase 2: Accruals & adjustments

### Step 6: Accrued expenses

For each recurring accrual the org runs whose last posting predates `2025-01-31`:

1. Compute the amount per the accrual's estimation method (`prior_month` via `search_journals`, `trailing_3m_avg`, `budget`, `fixed_amount`), rounded to 2 dp. Show the user the working (source figures, method, result).
2. The entries are two journals: the accrual dated `2025-01-31` (Dr the expense account / Cr Accrued Liabilities) and its reversal dated `2025-02-01` (the same lines, sides swapped).
3. Resolve each line's account to the org's own (`search_accounts`; create if missing and the user agrees).
4. `list_capsule_types` + `create_capsule` (type `Accrued Expenses`), then one `create_journal(valueDate: <entry date>, autoReference: true, journalEntries: [<entry lines>], capsuleResourceId: <capsule id>)` per entry: the accrual and its reversal.
5. `validate_journal_draft(resourceId: <id>)` for each draft journal.
6. After all accruals processed: `bulk_update_journals(items: [{resourceId: <id>, saveAsDraft: false}, ...])`.

Cross-check: `generate_trial_balance(endDate: '2025-01-31')`. Sum credit movements against accrual liability accounts. Verify `|sum - expected| ≤ materiality threshold`.

### Step 7: Prepaid expense recognition

Prepaid expenses live in the `deferrals` register, which posts each period's release itself:

```
get_deferral_totals(category: 'PREPAID_EXPENSE', endDate: '2025-01-31')
generate_deferrals_reconciliation_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-01-31')
```

1. The totals give `deferralAmount`, `amortizedAmount` and `remainingAmount` for the register; the reconciliation summary compares the register with the ledger per deferral account.
2. A reconciliation difference usually means a line posted to a deferral account that is not yet deferred. Find it with `search_deferral_eligible_lines`.
3. New prepaid this month (the bill is already posted to a deferral account): `create_deferral(reference, sourceLineResourceIds: [<the bill's line ids>], typeCode: <from search_deferral_types, categoryCode PREPAID_EXPENSE>, name, amortizationStartDate, effectiveLife: <months>, amortizationAccountResourceId: <the expense account>, saveAsDraft: false)`. The amount is the lines' net amount, not an input. Nothing is eligible until the account is marked as a deferral account (`search_deferral_accounts`); marking one (`mark_deferral_accounts`) changes org setup, so ask first. A draft posts nothing, so check the status before saying it is booked.

**Older manual schedules.** Prepaid set up before the register as future-dated DRAFT journals in a `Prepaid Expenses` capsule still need each period's journal finalized. For each existing `Prepaid Expenses` capsule (via `search_capsules(filter: {status: {eq: 'ACTIVE'}})` (capsule type is not filterable; see `building-blocks.md` § Filter limits)):

1. **STOP: do not select these with a filter.** Journals cannot be narrowed to one capsule by a filter: `JournalFilter` declares no `capsuleResourceId`, and `get_capsule` returns only `totalTransactions`, a count (measured 2026-09-07). A date+status search returns EVERY matching DRAFT in the org, including drafts a practitioner deliberately parked, so passing it to `bulk_update_journals(items: [{resourceId, saveAsDraft: false}])` finalizes unrelated work. `get_journal` does return the link as `capsule: {resourceId, type, title}` (measured 2026-09-23), so check each candidate journal's `capsule.resourceId` against this capsule, keep only the matches, and confirm the count with the practitioner before finalizing.
2. If empty: either the schedule was set up wrong (no journal for this period; investigate via `search_journals` without status filter to see if it's already ACTIVE, then skip), OR the practitioner posted it another way. Surface to practitioner.
3. If found: collect resourceIds, then `bulk_update_journals(items: [{resourceId: <id>, saveAsDraft: false}, ...])` (`bulk_finalize_drafts` takes invoices, bills and credit notes only, never journals).

Set up no new prepaid this way: new ones go in the register (item 3 above).

### Step 8: Deferred revenue recognition

Mirror of step 7, on the revenue side:

```
get_deferral_totals(category: 'DEFERRED_REVENUE', endDate: '2025-01-31')
```

The step 7 reconciliation summary already covers the deferred revenue accounts. New deferred revenue this month (the invoice is posted to a deferral account, a Current Liability): `create_deferral` from the invoice's lines, `typeCode` from `search_deferral_types` with `categoryCode` `DEFERRED_REVENUE`, and a Revenue account as `amortizationAccountResourceId`. Older `Deferred Revenue` capsules: find this period's DRAFT journal in each (one journal at a time, as in step 7), then `bulk_update_journals(items: [{resourceId, saveAsDraft: false}])`.

### Step 9: Depreciation

The `fixed_assets` register depreciates every ACTIVE asset on `STRAIGHT_LINE` or `CUSTOM_SCHEDULE` itself each month; a declining-balance asset belongs on a custom schedule (`building-blocks.md` § Scheduled entries). Verify the month's movement:

```
generate_fixed_assets_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-01-31', groupBy: 'CATEGORY')
search_fixed_assets(filter: {status: {eq: 'ACTIVE'}})
```

`depreciationMethod` is not a search filter: read it on each asset (`get_fixed_asset`). An ACTIVE asset on `NO_DEPRECIATION` that should depreciate (land does not) was depreciated by manual journals in older books. Confirm its method with the practitioner, then either:

- **Move it onto the register (preferred).** Work out the declining-balance charge per year from its remaining life, check the ranges with `preview_fixed_asset_custom_schedule(depreciableValueAmount, depreciationStartDate, effectiveLife, customSchedule)`, and only on the practitioner's yes `update_fixed_asset(resourceId, depreciationMethod: 'CUSTOM_SCHEDULE', customSchedule, depreciationExpenseAccountResourceId, accumulatedDepreciationAccountResourceId)` (Admin only on an active asset). Then read `get_fixed_asset_schedule(resourceId)` and make sure no month is charged both by the register and by an earlier manual journal.
- **Keep the manual journal for now.** Compute this month's charge: the year's opening net book value × (2 / useful life in years) / 12 for double declining balance (1.5 instead of 2 for 150%), never below the residual value, switching to straight-line over the remaining life once that is higher. Show the working, then post it with `create_journal` (Dr Depreciation Expense / Cr Accumulated Depreciation, dated the period end) into the asset's `Depreciation` capsule.

### Step 10: Employee benefit accruals

If the org has headcount and tracks leave balances, compute the monthly accrual: headcount × leave days per year × average daily rate / 12, rounded to 2 dp; the last month of the FY takes the rounding difference. Show the working.

On first month of FY only: `create_capsule` (type `Employee Benefits`), then either post the 12 monthly journals (Dr Leave Expense / Cr Leave Liability) with `capsuleResourceId`, or, since the amount is the same every month, one `create_scheduled_journal(startDate, endDate, repeat: 'MONTHLY', valueDate, schedulerEntries, capsuleResourceId)`. A schedule only fits when every period's amount is identical, and the final period can differ from the others by a few cents (it absorbs the rounding): when it does, end the schedule one period early and post the last period as a single `create_journal` with `capsuleResourceId`. Subsequent months: the scheduler emits automatically (or finalize that month's draft). Recompute when headcount or the daily rate changes materially.

### Step 11: Loans and leases

The `loans` register posts each month's interest and the current/non-current move itself, never cash: the user records every repayment and drawdown. Check:

```
get_loan_totals(endDate: '2025-01-31')
generate_loans_reconciliation_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-01-31')
```

A non-zero difference means a missed, late, partial or mis-coded installment: name the account and amount and check that month's bank entries. If the user paid late or only in part and an event is due, `calculate_loan_opening_balance(resourceId, eventType, date)` suggests the balance to pass to the event. A rate change from the lender is `change_loan_rate` (preview first with `preview: true`), never an edit of the loan.

New loan drawn this month: `preview_loan_schedule(kind, principalAmount, drawdownDate, annualInterestRate, dayCount, repaymentShape, loanTerm)` to show the user the installments, then `create_loan` with the same terms, `reference`, `name`, `typeCode` (`search_loan_types`), the current and non-current liability and interest expense accounts, and `saveAsDraft: false`. The user records the drawdown cash themselves (Dr Bank / Cr the non-current loan account).

Leases: the `leases` register posts interest, depreciation and the liability split itself; rent bills and payments are coded to the current lease liability. Check `get_lease_totals(endDate: '2025-01-31')` and `generate_leases_reconciliation_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-01-31')`: a liability difference almost always means a rent bill coded elsewhere, posted in another month, or not booked.

**Older manual loan schedules.** Loans set up before the register as future-dated DRAFT journals in a loan capsule: for each active loan capsule (via `search_capsules(filter: {status: {eq: 'ACTIVE'}})` (capsule type is not filterable; see `building-blocks.md` § Filter limits)):

1. **STOP: do not select these with a filter.** Journals cannot be narrowed to one capsule by a filter: `JournalFilter` declares no `capsuleResourceId`, and `get_capsule` returns only `totalTransactions`, a count (measured 2026-09-07). A date+status search returns EVERY matching DRAFT in the org, including drafts a practitioner deliberately parked, so passing it to `bulk_update_journals(items: [{resourceId, saveAsDraft: false}])` finalizes unrelated work. `get_journal` does return the link as `capsule: {resourceId, type, title}` (measured 2026-09-23), so check each candidate journal's `capsule.resourceId` against this capsule, keep only the matches, and confirm the count with the practitioner before finalizing.
2. Should return exactly one DRAFT journal per active loan. Each is a 3-line entry (debit Loan Payable, debit Interest Expense, credit Cash) with the correct amortization split for the period.
3. Collect resourceIds, then `bulk_update_journals(items: [{resourceId: <id>, saveAsDraft: false}, ...])`.
4. Do NOT post a second, manual loan-interest accrual when the period's journal already exists from setup; its split follows the schedule posted at setup.

Offer to move a manually kept loan onto the register so later closes need none of this: `create_loan` with `trackingStartDate` (the go-live date) and `openingPrincipalAmount` (the principal outstanding then), after `preview_loan_schedule` with the remaining terms. The opening principal stays in the balance already on the books; delete or stop the capsule's DRAFT journals dated after go-live only with the practitioner, one journal at a time, so no month is booked twice.

## Phase 3: Valuations

### Step 12: FX revaluation (verification only; Jaz auto-handles)

**Jaz auto-handles FX revaluation for ALL foreign-currency monetary balances** (AR, AP, cash, bank, intercompany journals, term deposits, FX provisions). Period-end translation per IAS 21.23 happens inside the platform automatically. **DO NOT post your own revaluation figure (would double-post).**

This step is a verification cross-check. If the org is multi-currency:

1. Pull what Jaz auto-posted to FX accounts during the period:
```
search_accounts(filter: {name: {in: ['FX Unrealized Gain', 'FX Unrealized Loss', 'FX Bank Revaluation']}})
generate_general_ledger(startDate: '2025-01-01', endDate: '2025-01-31', accountResourceIds: [<FX account ids>], groupBy: 'ACCOUNT')
```

2. For each foreign-currency monetary balance at period end (from a separate `generate_general_ledger` filtered to non-base-currency accounts), independently compute the unrealized gain or loss:
```
base value at closing = foreign amount / closing rate     # a list_currency_rates value at 2025-01-31 (functional-to-source)
base value at book    = foreign amount / book rate        # the rate the balance is carried at
difference            = base value at closing - base value at book
```
An everyday "1 USD = 1.35 SGD" quote runs the other way: multiply by it instead of dividing. For an asset (receivable, cash) a positive difference is a gain; for a liability (payable) it is a loss. Round each to 2 dp and show the working.

3. Sum your independent gain/loss across all foreign balances. Compare against Jaz's auto-posted FX totals from step 1. Variance > materiality threshold → investigate (likely causes: settlement-realized FX shifts, explicit `currency.exchangeRate` overrides, multi-leg FX through bank-side spreads).

4. Keep the verification output for audit-prep step 8 supporting schedules.

Bank FX is revaluation, not realized: bank/cash FX uses `FX Bank Revaluation` (not Realized). AR/AP FX uses both Realized (settlement) and Unrealized (period-end translation).

### Step 13: ECL review (typically quarterly, monthly check)

Mental check on AR aging > 90d bucket changes. If material change vs prior month, compute the ECL:

```
required allowance = Σ (bucket balance from generate_aged_receivables × that bucket's rate from the org ECL loss-rate matrix)
adjustment         = required allowance - TB balance of Allowance for Doubtful Debts
```

Show the working per bucket. If the adjustment is non-zero, post it with one `create_journal` (Dr Bad Debt Expense / Cr Allowance for Doubtful Debts for an increase; the reverse for a release) into an `ECL Provision` capsule.

For most SMBs, formal ECL adjustment runs in `quarter-end-close.md`. Skip in routine monthly close unless a major customer default / dispute occurred.

## Phase 4: Verification

### Step 14: Trial balance

```
generate_trial_balance(endDate: '2025-01-31')
```

Save the close trial balance for the period (you'll diff next month against it). Assert:
- Debits == Credits (exact).
- Cash / bank balances match step 3 bank reconciliation summaries.
- AR balance == `generate_aged_receivables.totalOutstanding` from step 4.
- AP balance == `generate_aged_payables.totalOutstanding` from step 5.
- No unexpected balances (negative cash, credit balances on expense accounts).

### Steps 15-16: P&L + Balance Sheet

```
generate_profit_and_loss(startDate: '2025-01-01', endDate: '2025-01-31')
generate_balance_sheet(snapshotDate: '2025-01-31')
```

Save both. Assert: BS Total Assets == Total Liabilities + Total Equity. P&L net profit ties to BS Equity Movement.

### Step 17: Prior-month variance + draft gate

Compare against the prior period's close trial balance. Surface to the user the top 3 deltas where `|delta| > materiality threshold`, descending magnitude, with a 1-line possible-explanation. When the practitioner accepts a variance as explained, record the judgment: `jot(kind: RISK)` naming the account, the delta, and the accepted explanation.

```
search_journals(filter: {status: {eq: 'DRAFT'}, valueDate: {between: ['2025-01-01', '2025-01-31']}})
search_invoices(filter: {status: {eq: 'DRAFT'}, valueDate: {between: ['2025-01-01', '2025-01-31']}})
search_bills(filter: {status: {eq: 'DRAFT'}, valueDate: {between: ['2025-01-01', '2025-01-31']}})
```

All three must return zero. If any rows: classify per practitioner judgment, then finalize the keep-set (`bulk_update_journals` for journals, `bulk_finalize_drafts` for invoices and bills) OR delete via `delete_journal` / `delete_invoice` / `delete_bill`. Record the judgment: `jot(kind: SCOPE)` naming which drafts were finalized, which were deleted, and the rule applied.

## Phase 5: Lock

### Step 18: Move lock date forward

```
update_account(resourceId: <CoA root>, lockDate: '2025-01-31')
```

Locks the period, which prevents accidental backdated entries. Move forward only. Reverse only if posting corrections (and re-lock immediately after).

If residuals were documented at steps 3 or 17, record the judgment after the lock lands: `jot(kind: RISK)` naming the residuals carried into the locked period.

---

## Common error classes and recovery

| Source | Error | Recovery |
|--------|-------|----------|
| `search_bank_records` | 404 | Account doesn't exist or the bank account resourceId is stale. Re-run `list_bank_accounts`. |
| `quick_reconcile` | 422 `amount_mismatch` | Cascade tolerance too loose. Surface to the user; accept manually OR reject. |
| `reconcile_invoice_receipt` | 422 `invoice_status_invalid` | Matched invoice still DRAFT. `finalize_invoice(resourceId: <id>)` first. |
| `reconcile_*` | (any), NOT idempotent | On 500 / network error, do NOT retry. Confirm reconciled state via `view_auto_reconciliation` or `search_bank_records(status: 'RECONCILED')` first. |
| `create_journal` (computed entry) | 422 on an account or contact id | An account named in your working was not resolved to a real account. `search_accounts` / `search_contacts`; create if missing. Halt and surface to the user. |
| `create_deferral` | Nothing eligible / line not found | The line's account is not marked as a deferral account. `search_deferral_accounts`; ask before `mark_deferral_accounts`. |
| `generate_loans_reconciliation_summary` | Non-zero difference | A repayment missed, late, partial or coded to another account. Name the account and month; the user records or recodes it. |
| `bulk_update_journals` | 422 `journal_unbalanced` | A draft's debits and credits differ. Halt; do not retry without manual review. |
| `update_account` lockDate | 422 `lock_date_violated` | Open drafts in the period. Re-run step 17 gates. |
| `update_account` lockDate | 422 `period_already_locked` | Period already closed. Confirm with the user before re-opening. |
| FA `depreciation` posting | 0 movement when expected | Asset not `status: ACTIVE` in FA register. `update_fixed_asset(resourceId: <id>, isDraftToActive: true)` first. |

---

## Cross-references

- `quarter-end-close.md`: invokes this job ×3, then adds GST-specific extras (GST filing, F5 box mapping) and other quarterly steps.
- `year-end-close.md`: the final monthly close for the FY runs before year-end-close + audit-prep.
- `bank-recon.md`: the step-3 detail.
