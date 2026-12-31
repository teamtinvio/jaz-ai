# Audit Preparation

> Compile the report pack + supporting schedules + reconciliations an auditor or tax agent needs to issue an opinion or file a return. Walk the steps below in order, calling the named platform tools directly.

## Tools and registers this job uses

### Platform tools: financial statements
- **`generate_trial_balance(endDate: <FY-end>)`** (step 2): master reconciliation. Every other report ties back to this.
- **`generate_balance_sheet(snapshotDate: <FY-end>)`**: step 3.
- **`generate_profit_and_loss(startDate: <FY-start>, endDate: <FY-end>)`**: step 3.
- **`generate_cashflow(startDate, endDate)`**: step 4.
- **`generate_equity_movement(primarySnapshotStartDate, primarySnapshotEndDate)`**: step 4.
- **`generate_general_ledger(startDate, endDate, groupBy: 'ACCOUNT')`** (step 5): the auditor's primary working document.

### Platform tools: supporting schedules
- **`generate_aged_receivables(endDate)` / `generate_aged_payables(endDate)`**: step 6.
- **`generate_bank_reconciliation_summary(bankAccountResourceId, primarySnapshotStartDate, primarySnapshotEndDate)` / `generate_bank_reconciliation_details(bankAccountResourceId, primarySnapshotStartDate, primarySnapshotEndDate, filter)` per bank account**: step 7. NON-NEGOTIABLE deliverable.
- **`generate_bank_balance_summary(primarySnapshotDate)`**: step 7. Cross-reference to bank confirmation letters.
- **`generate_fixed_assets_summary(primarySnapshotStartDate, primarySnapshotEndDate, groupBy)` / `generate_fixed_assets_reconciliation_summary(primarySnapshotStartDate, primarySnapshotEndDate)`**: step 8.
- **`generate_vat_ledger(startDate, endDate)`**: step 9. Annual total ties to sum of quarterly F5 returns.

### Platform tools: XLSX deliverables
- **`download_export(exportType: '<type>', startDate, endDate)`** (step 10): XLSX download link (~5 min expiry). Its `exportType` enum is the full list; supported types include `trial-balance`, `profit-and-loss`, `balance-sheet`, `general-ledger`, `ar-report`, `ap-report`, `cashflow`, `analysis-anomalous-bills`, `analysis-anomalous-invoices`, `analysis-cashflow-anomalies`, `analysis-gl-journal-audit`, `analysis-exchange-rate-audit`, `analysis-receivables-customer-risk`, `analysis-cash-expense-health`. The audit-analyses are essential pre-emptive flags for the auditor.

### Platform tools: completeness gates
- **`search_journals(filter: {status: {eq: 'DRAFT'}, valueDate: {between: [<FY-start>, <FY-end>]}})`** (step 12): must return zero rows before pack hand-off.
- **`search_invoices(filter: {status: {eq: 'DRAFT'}, valueDate: {between: [<FY-start>, <FY-end>]}})`** (step 12): same gate, sales side.
- **`search_bills(filter: {status: {eq: 'DRAFT'}, valueDate: {between: [<FY-start>, <FY-end>]}})`** (step 12): same gate, purchases side.
- **`bulk_update_journals(items: [{resourceId: <id>, saveAsDraft: false}, ...])`** (step 12 fallback): clear residual drafts before pack hand-off.
- **`update_account(resourceId: <CoA root>, lockDate: <FY-end>)`** (step 12 final): lock the period to prevent backdated entries during fieldwork.

### Platform tools: register schedules (step 8)
- **Loans**: `generate_loans_summary` (borrowings note), `generate_loans_roll_forward`, `generate_loans_maturity_analysis` (liquidity note), `generate_loans_interest`, `generate_loans_related_party`, `generate_loans_reconciliation_summary`, each with `primarySnapshotStartDate` + `primarySnapshotEndDate`; per loan `get_loan_schedule(resourceId)`.
- **Leases (IFRS 16)**: `generate_leases_summary(primarySnapshotStartDate, primarySnapshotEndDate)` (the lease note) + `generate_leases_reconciliation_summary`; per lease `get_lease_schedule(resourceId)`.
- **Prepaid expenses and deferred revenue**: `generate_deferrals_summary(primarySnapshotStartDate, primarySnapshotEndDate)` + `generate_deferrals_reconciliation_summary`.
- **Fixed assets**: per asset `get_fixed_asset_schedule(resourceId)`; disposals `get_fixed_asset_disposal_totals(endDate)`.

### Figures you compute (step 8; show the working, no operation computes them)
- **ECL provision matrix per IFRS 9**: Σ (aging-bucket balance × loss rate) against the allowance on the TB.
- **Fixed-deposit interest accrual**: principal × annual rate × days / 365 (or the deposit's compounding terms) to FY-end, against accrued interest on the TB.
- **IAS 37 provisions**: present value and unwinding to FY-end.

### Cross-references
- Runs after year-end-close; it's the bridge between year-end close and the corporate income tax filing, which the company's tax agent prepares.
- Org inputs this job needs (confirm with the user when not already on file): whether a statutory audit is required, the tax jurisdiction (`SG` | `PH`), and the FY-end; these scope the deliverables.
- Sibling jobs: `year-end-close.md` (must complete BEFORE this job; audit-prep assumes books are closed), plus the corporate income tax filing (SG: with IRAS; PH: ITR with BIR) that consumes the pack this job produces (see step 13).
- Payload shapes: each operation's own parameters (`describe_capabilities` with its namespace; on the connector, `capabilities_read`). Watch: `endDate` not `startDate` for AR/AP point-in-time reports, `generate_general_ledger` pages by ROW offset, not page number, and response dates are epoch ms.

---

## Who needs this

| Situation | SG | PH |
|-----------|----|----|
| Statutory audit required | Revenue > S$10M, assets > S$10M, or employees > 50 | All stock corporations, paid-up capital > PHP 50K |
| Tax filing only | All companies file Form C / C-S with IRAS | All companies file ITR with BIR |
| Compilation by accountant | Small exempt private companies | N/A |

Even small exempt SG companies need this pack for the external accountant who prepares the financial statements and the tax return.

## Step 1: Scope the deliverables

The jurisdiction-specific deliverable list. SG: TB / BS / P&L / CF / EM / AR aging / AP aging / bank recon / FA register / GST F5 yearly / supporting schedules. PH: same + ITR-specific schedules.

## Step 2: Trial balance (the master)

```
generate_trial_balance(endDate: '2025-12-31', currencyCode: <base currency>)
```

Save the FY trial balance. Verify: every report from step 3 onwards must tie back to a TB line.

## Step 3: Primary financial statements

```
generate_balance_sheet(snapshotDate: '2025-12-31')
generate_profit_and_loss(startDate: '2025-01-01', endDate: '2025-12-31')
```

Optional comparative:
```
generate_profit_and_loss(startDate: '2024-01-01', endDate: '2024-12-31')
generate_balance_sheet(snapshotDate: '2024-12-31')
```

Assert: BS Total Assets = Total Liabilities + Total Equity. P&L Net Profit ties to Equity Movement (step 4) `netProfit` line.

## Step 4: Cashflow + Equity Movement

```
generate_cashflow(startDate: '2025-01-01', endDate: '2025-12-31')
generate_equity_movement(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31')
```

Cashflow classifies into Operating / Investing / Financing per IAS 7. Equity Movement reconciles opening equity → net profit → dividends → other movements → closing equity. The closing equity must tie to BS step 3 Total Equity.

## Step 5: General Ledger (auditor's working document)

```
generate_general_ledger(startDate: '2025-01-01', endDate: '2025-12-31', groupBy: 'ACCOUNT')
```

The tool returns 50 rows per call by default. Page it at `limit` 50-100: a GL row is about 1KB, so larger pages get cut to the tool's result cap and come back with `_truncated`. The offset is a ROW offset: step it by the rows the call actually returned, which is what `_paging.nextOffset` holds, and stop when `_paging.nextOffset` is absent. Keep the full GL for the pack, since the auditor will sample-test from it: get it as one file with `download_export(exportType: 'general-ledger', startDate, endDate)`, which returns the XLSX. Do not page a very large ledger to the end: the highest `offset` is 65536. If the export is refused as too large or takes too long, export one month or quarter at a time.

## Step 6: AR / AP aging

```
generate_aged_receivables(endDate: '2025-12-31')
generate_aged_payables(endDate: '2025-12-31')
```

Use `endDate` not `startDate` (point-in-time snapshot). Assert:
- `aged_ar.totalOutstanding == TB['Accounts Receivable'].balance` (recoverability gate; auditor tests > 90d aging for ECL adequacy).
- `aged_ap.totalOutstanding == TB['Accounts Payable'].balance` (completeness gate).

If ECL provision feels inadequate for the > 90d bucket, compute the ECL immediately:
```
required allowance = Σ (aged AR bucket balance × the org's loss rate for that bucket)
top-up             = required allowance - TB balance of Allowance for Doubtful Debts
```
Show the bucket table, and post any top-up provision yourself: `create_capsule` (type `ECL Provision`), then `create_journal` with `capsuleResourceId` (route 2 in `building-blocks.md` § Scheduled entries). This avoids an auditor-proposed adjustment at fieldwork.

## Step 7: Bank reconciliation (NON-NEGOTIABLE)

```
generate_bank_reconciliation_summary(bankAccountResourceId: <each bank account>, primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31')
generate_bank_reconciliation_details(bankAccountResourceId: <each bank account>, primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31', filter: {valueDate: {range: ['2025-01-01', '2025-12-31']}})
generate_bank_balance_summary(primarySnapshotDate: '2025-12-31')
```

For each bank account: `unreconciledCount` MUST be 0 OR every unreconciled item has a documented timing-difference explanation. The auditor will request bank confirmation letters DIRECTLY from your banks; `generate_bank_balance_summary` total must reconcile to those letters within tolerance.

If `unreconciledCount > 0`: halt audit-prep and route back to `bank-recon.md` job. Do NOT hand the pack to the auditor with unreconciled items.

## Step 8: Fixed assets + supporting schedules

```
generate_fixed_assets_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31', groupBy: 'CATEGORY')
generate_fixed_assets_reconciliation_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31')
```

Assert: `fa_recon.openingNbv + additions - disposals - depreciation == fa_recon.closingNbv == TB['Fixed Assets'].balance`.

Loans, leases, prepaid expenses and deferred revenue come from their registers, which hold the schedules the auditor tests:
```
generate_loans_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31')
generate_loans_maturity_analysis(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31')
generate_loans_reconciliation_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31')
generate_leases_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31')
generate_leases_reconciliation_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31')
generate_deferrals_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31')
generate_deferrals_reconciliation_summary(primarySnapshotStartDate: '2025-01-01', primarySnapshotEndDate: '2025-12-31')
```
Assert each reconciliation shows no difference; a difference routes back to `month-end-close.md` steps 7-8 (deferrals) or 11 (loans, leases). Add `generate_loans_related_party` for director, shareholder and intercompany loans.

For schedules outside the registers (ECL, fixed deposits, IAS 37 provisions, intercompany, and any loan or lease still kept manually), pull the underlying capsules:
```
search_capsules(filter: {status: {eq: 'ACTIVE'}}) (capsule type is not filterable; see `building-blocks.md` § Filter limits)
```
For each capsule, recompute the schedule yourself with the method in `building-blocks.md` § Scheduled entries and tie it to the TB. Keep one schedule per capsule with the working shown; the auditor uses these to test the IFRS 9 / IFRS 16 / IAS 37 measurements.

## Step 9: Tax ledger

```
generate_vat_ledger(startDate: '2025-01-01', endDate: '2025-12-31')
```

For SG: annual total ties to sum of 4 quarterly GST F5 returns. For PH: annual total ties to monthly VAT returns + quarterly summary. The annual reconciliation should already be clean if the `gst-vat-filing.md` job ran each period.

## Step 10: XLSX deliverables (pre-empt auditor requests)

For each report the auditor needs in their workpapers:

```
download_export(exportType: 'trial-balance', startDate: '2025-01-01', endDate: '2025-12-31', currencyCode: <base currency>)
```

Returns `{ fileName, fileUrl }` (link valid ~5 min). Download immediately (URL expires fast). Repeat for: `profit-and-loss`, `balance-sheet`, `general-ledger`, `ar-report`, `ap-report`, `cashflow`.

**Pre-emptive audit analyses** (run BEFORE handing over the pack; fix what they'd find):
- `download_export(exportType: 'analysis-anomalous-bills', startDate, endDate)`: flag bills with unusual amounts vs supplier history
- `download_export(exportType: 'analysis-anomalous-invoices', startDate, endDate)`: same, customer side
- `download_export(exportType: 'analysis-gl-journal-audit', startDate, endDate)`: flags unbalanced / round-number / large-value journals likely to draw auditor scrutiny
- `download_export(exportType: 'analysis-exchange-rate-audit', startDate, endDate)`: FX rates outside expected band
- `download_export(exportType: 'analysis-cash-expense-health', startDate, endDate)`: cash-only expense patterns auditors flag

If any analysis surfaces issues, fix BEFORE the auditor sees them. Document the corrections.

## Step 11: Reconciliation checklist

Before pack hand-off, assert each row:

| Account | Source | Must match |
|---------|--------|------------|
| Cash / Bank | step 7 bank recon | bank confirmation letters |
| Accounts Receivable | step 6 AR aging | TB AR line |
| Accounts Payable | step 6 AP aging | TB AP line |
| Fixed Assets NBV | step 8 FA register | TB FA lines (gross + accumulated dep) |
| Loan Payable | step 8 `generate_loans_reconciliation_summary` (manual loans: the capsule schedule) | TB Loan Payable lines (current + non-current) |
| Lease Liability | step 8 `generate_leases_reconciliation_summary` (manual leases: the capsule schedule) | TB Lease Liability lines (current + non-current) |
| Prepaid / Deferred Revenue | step 8 `generate_deferrals_reconciliation_summary` | TB deferral account lines |
| Revenue | step 3 P&L | step 9 VAT ledger Box 1+2+3 totals |
| GST Receivable / Payable | step 9 VAT ledger | TB GST Control account |

Any mismatch beyond the materiality threshold halts the pack and routes back to the originating job.

## Step 12: Completeness gates (final)

```
search_journals(filter: {status: {eq: 'DRAFT'}, valueDate: {between: ['2025-01-01', '2025-12-31']}})
search_invoices(filter: {status: {eq: 'DRAFT'}, valueDate: {between: ['2025-01-01', '2025-12-31']}})
search_bills(filter: {status: {eq: 'DRAFT'}, valueDate: {between: ['2025-01-01', '2025-12-31']}})
```

ALL three must return zero. If any return rows: collect `resourceId`s, classify (delete vs finalize) per practitioner judgment, and `bulk_update_journals(items: [{resourceId, saveAsDraft: false}, ...]) for journals; bulk_finalize_drafts(items: [{type, resourceId}, ...]) for invoices/bills/CN` for the keep-set.

Then lock the period:
```
update_account(resourceId: <CoA root>, lockDate: '2025-12-31')
```

This prevents backdated entries during fieldwork. If the auditor needs to post AJEs, lift the lock temporarily, post, re-lock; do NOT leave it open during fieldwork.

## Step 13: Hand-off to the tax agent

The pack is now ready. Jaz does not compute corporate income tax: hand the pack to the company's tax agent, or to whoever files with IRAS (SG) or BIR (PH). They use:
- TB + P&L + BS for the tax computation and the form's eligibility checks
- Audit-analyses for management-letter content
- Loan / lease / FA schedules for tax add-backs and capital allowances
- VAT ledger annual reconciliation for the GST/VAT return cross-tie

---

## Common error classes and recovery

| Source | Error | Recovery |
|--------|-------|----------|
| `generate_*` | 422 `period_not_closed` | Year-end close incomplete. Route to `year-end-close.md` first. |
| `generate_bank_reconciliation_summary` / `generate_bank_reconciliation_details` | `unreconciledCount > 0` | Route to `bank-recon.md`; do NOT hand pack with this open. |
| `download_export` | 422 `REPORT_TOO_LARGE` | The general ledger has too many rows for one file. Export one month or quarter at a time. |
| `download_export` | 500 after about 60 seconds, or a timeout | The report took too long. Export a shorter period, or contact support@jaz.ai. |
| `update_account` | 422 `lock_date_in_future` | The CoA `lockDate` must be ≤ the period end date. Use today if unsure. |
| Reconciliation | TB AR ≠ AR aging | Likely a mid-period credit-note application missed. `search_customer_credit_notes(filter: {valueDate: {between: ...}})` and verify each was applied via `apply_credits_to_invoice`. |
| Reconciliation | TB Cash ≠ bank balance summary | Unposted bank journal or unreconciled item. Re-run step 7. |
| Step 12 gate | Drafts present at year-end | Either clear (finalize) or document the residuals and surface to the user. NEVER hand the pack over with drafts in the audit period. |

---

## Tips

- **Start in January for prior FY.** Don't wait for the auditor's request list. Generate the pack in early January; have it ready before the engagement begins. Faster + cheaper audit.
- **Bank confirmation letters take 2-4 weeks.** Request them from each bank in early January. The auditor will independently request these; yours is for self-verification.
- **Pre-emptive audit-analyses are the differentiator.** Most accountants hand over the standard pack and wait for queries. Running the 5 `analysis-*` exports proactively in step 10 catches what the auditor would catch, at zero auditor cost.
- **SG IRAS deadlines:** Form C-S/C: November 30 of the following year. ECI: within 3 months of FY-end. GST F5: 1 month after each quarter-end.
- **Common audit queries:** "Revenue by customer" → AR Summary; "Top 10 expenses" → P&L sorted; "Related party transactions" → tag during the year, not at audit time; "Variance explanation" → month-by-month P&L.

---

## Cross-references

- `year-end-close.md`: must complete first; audit-prep assumes the books are closed.
- Corporate income tax filing: done by the company's tax agent from this pack (step 13); Jaz does not compute it.
- `gst-vat-filing.md`: keeps per-quarter F5 reconciliations clean; audit-prep step 9 trusts those.
- `jaz-conversion` skill: when a conversion happened mid-FY (rare), the audit pack must include a "conversion period" note explaining the mid-FY data load.
