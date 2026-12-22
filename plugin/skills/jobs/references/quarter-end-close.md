# Quarter-End Close

> Monthly close × 3 + quarterly extras (GST/VAT filing, formal ECL review, bonus true-up, intercompany recon, provision unwinding finalize). Walk the phases below in order, calling the named platform tools directly.

## Tools and computed figures this job uses

### Orchestration
- **`month-end-close.md`**: invoked 3× in standalone mode (months 1, 2, 3 of the quarter) before quarterly extras.

### Platform tools: quarterly extras
- **`generate_vat_ledger(startDate: <Q-start>, endDate: <Q-end>)`**, Q1 GST/VAT filing prep: full quarterly tax ledger.
- **`generate_aged_receivables(endDate: <Q-end>)`**: Q2 ECL formal review input.
- **ECL computed by you**, then `create_capsule` + `create_journal` with `capsuleResourceId`: Q2 ECL top-up if material (route 2 in `building-blocks.md` § Scheduled entries).
- **`search_journals(filter: {tags: {eq: 'bonus-accrual'}, valueDate: {between: [<Q-start>, <Q-end>]}})`**: Q3 bonus YTD pull.
- **`create_journal(...)`**: Q3 bonus true-up adjustment (manual one-off).
- **`search_capsules(filter: {status: {eq: 'ACTIVE'}})` (capsule type is not filterable; see `building-blocks.md` § Filter limits)**: Q4 IC reconciliation per pair of entities (multi-org coordination; see `building-blocks.md` § Intercompany).
- **`search_capsules(filter: {status: {eq: 'ACTIVE'}})` (capsule type is not filterable; see `building-blocks.md` § Filter limits) + `bulk_update_journals(items: [{resourceId: <id>, saveAsDraft: false}, ...])`**: Q5 finalize each provision capsule's quarter-end DRAFT unwinding journals.
- **`generate_trial_balance(endDate: <Q-end>)`**: verification.
- **`update_account(resourceId: <CoA root>, lockDate: <Q-end>)`**: final lock.

### Figures you compute (no operation computes them; show the working)
- **ECL**: Q2: Σ (aging-bucket balance × loss rate), less the existing allowance.
- **IAS 37 provision**: Q5: present value and monthly unwinding, recomputed when an input changes.
- **Bonus true-up**: Q3: revised full-year estimate × months elapsed / 12, less what is accrued.

### Cross-references
- Org inputs this job needs (confirm with the user when not already on file): the GST scheme (`quarterly` | `monthly` | `not-registered`), the materiality threshold, any intercompany arrangements, the bonus policy, and the ECL loss-rate matrix.
- Sibling jobs: `month-end-close.md` (Phase 1-5 invokes 3×), `gst-vat-filing.md` (Q1 detail), `year-end-close.md` (annual, builds on this).
- Figures you compute: ECL (collective provision), bonus true-up, IAS 37 provisions; formulas in `building-blocks.md` § Scheduled entries. Intercompany: `building-blocks.md` § Intercompany.

---

## Standalone vs Incremental

- **Standalone:** all month-end steps for months 1-3, then quarterly extras. Use when months haven't been closed yet.
- **Incremental:** quarterly extras only. Use when all 3 months are already closed and locked.

Months MUST be closed in order. Month 1 locked → Month 2 close → Month 2 locked → Month 3 close. Quarterly extras assume the 3 monthly closes are complete and current.

## Phase sequence

Standalone: run all month-end steps for months 1-3 (Phase 1-5), then the quarterly extras (Phase 6), then quarterly verification + lock (Phase 7-8). Incremental: quarterly extras only.

## Phase 1-5: Monthly closes (×3), IF standalone

Invoke `month-end-close.md` job for each of months 1, 2, 3 of the quarter. By end of phase 5: all 3 months individually closed + locked.

## Phase 6: Quarterly extras

### Q1: GST/VAT filing preparation

```
generate_vat_ledger(startDate: '2025-01-01', endDate: '2025-03-31')
```

Save the quarter's VAT ledger. Verify:
- Output tax total == sum of GST on all sales invoices in the quarter (per `search_invoices(filter: {valueDate: {between: [<Q-start>, <Q-end>]}})` × tax-profile lookup).
- Input tax total == sum of GST on all purchase bills less blocked items.

For SG: file F5 via myTax Portal within 1 month of Q-end. Box mappings:
- Box 1 (Total Sales): total revenue including zero-rated and exempt
- Box 6 (Output Tax): tax-ledger output total
- Box 7 (Input Tax): tax-ledger input total (net of blocked input tax; see `gst-vat-filing.md` step 4)

For PH: file BIR Form 2550Q within 25 days of Q-end. Quarterly total = sum of the 3 monthly Form 2550M filings.

Full step-by-step in `gst-vat-filing.md`.

### Q2: ECL formal review

```
generate_aged_receivables(endDate: '2025-03-31')
```

Compute the required allowance per bucket, with each rate from the org ECL loss-rate matrix. Worked example:

| Bucket | Balance | Rate | ECL |
|--------|---------|------|-----|
| Current | 100,000 | 0.5% | 500.00 |
| 1-30 days | 50,000 | 2% | 1,000.00 |
| 31-60 days | 20,000 | 5% | 1,000.00 |
| 61-90 days | 10,000 | 10% | 1,000.00 |
| 91+ days | 5,000 | 50% | 2,500.00 |
| **Required allowance** | | | **6,000.00** |

Adjustment = required allowance − the TB balance of Allowance for Doubtful Debts. If the adjustment exceeds the materiality threshold, show the user the table and, once they agree:

```
list_capsule_types()
create_capsule(capsuleTypeResourceId: <ECL Provision type id>, title: 'ECL Provision 2025-Q1')
create_journal(valueDate: '2025-03-31', autoReference: true, journalEntries: [<Dr Bad Debt Expense / Cr Allowance for Doubtful Debts for the adjustment; reversed for a release; accounts resolved via search_accounts>], capsuleResourceId: <capsule id>)
update_journal(resourceId: <ecl journal>, saveAsDraft: false)
```

Save the ECL analysis (the bucket table) for the quarter; the auditor will request it each quarter.

### Q3: Bonus accrual true-up

If the org has a bonus policy with an estimation method:

```
search_journals(filter: {tags: {eq: 'bonus-accrual'}, valueDate: {between: ['2025-01-01', '2025-03-31']}})
```

Sum YTD accruals. Re-estimate full-year bonus per current performance data. If revised quarterly estimate ≠ already-accrued amount: post manual `create_journal` true-up against `Bonus Expense` / `Bonus Payable` for the delta.

### Q4: Intercompany reconciliation

If the org has intercompany arrangements:

For each arrangement (per pair of entities):
1. Per-entity TB pull: `generate_trial_balance(endDate: '2025-03-31')` under EACH entity's org credentials (multi-org work; see `building-blocks.md` § Multi-org work).
2. Verify `Entity A's IC Receivable balance == Entity B's IC Payable balance` (sign flipped).
3. Investigate discrepancies (timing, FX, missing posting).
4. If settling balances: `pay_bill` in the payer org and `pay_invoice` in the payee org, with the same bank reference (`building-blocks.md` § Intercompany).

Full pattern in `building-blocks.md` § Intercompany.

### Q5: Provision unwinding finalize

For each active IAS 37 provision capsule:

```
search_capsules(filter: {status: {eq: 'ACTIVE'}})
```

Per capsule: this period's quarter-end unwinding DRAFT journals (3 monthly DRAFTs posted at provision setup) should already be in the capsule. Verify and finalize:

> **STOP: this step cannot be scoped, and must not be automated.** Narrowing journals to one
> capsule is not possible: `JournalFilter` declares no `capsuleResourceId`, a journal search row carries no
> capsule link even at `view: 'full'`, and `get_capsule` returns
> only `totalTransactions`, a count (measured 2026-09-07). `get_journal` on one journal does return its `capsule` (`{resourceId, type, title}`, verified 2026-10-02), so a candidate can be confirmed one at a time. A search by date and status alone
> returns **every** matching DRAFT in the org, including drafts a practitioner deliberately parked,
> so feeding it to `bulk_update_journals(items: [{resourceId, saveAsDraft: false}])` or `delete_journal` would finalize or
> destroy unrelated work. Surface the capsule and its expected journal count to the practitioner and
> let them identify the journals; do not select them with a filter.

If the user determines remeasurement is needed (cash-flow estimate changed, discount rate moved), recompute with the new inputs and show the working:

```
new carrying amount = expected outflow / (1 + r/12)^n      # r = annual pre-tax discount rate, n = months left to settlement
adjustment          = new carrying amount - current carrying amount (TB balance of the provision)
monthly unwinding   = opening carrying amount × r/12, month by month; the last month takes the rounding
```

Post the adjustment (Dr the provision expense / Cr Provision for an increase; the reverse for a decrease), delete the remaining DRAFT unwinding journals (identified one at a time with the practitioner, as above), then post the new unwinding journals (Dr Finance Cost / Cr Provision) into the capsule.

## Phase 7: Quarterly verification

```
generate_trial_balance(endDate: '2025-03-31')
generate_profit_and_loss(startDate: '2025-01-01', endDate: '2025-03-31')
generate_balance_sheet(snapshotDate: '2025-03-31')
```

Save the quarter's reports. Quarterly-specific assertions:
- Tax ledger output tax == sum-of-quarter sales GST.
- Tax ledger input tax == sum-of-quarter purchase GST less blocked.
- `Allowance for Doubtful Debts` == the required allowance from Q2.
- `Bonus Liability` reasonable vs YTD accrual + true-ups.
- IC balances net to zero across paired entities (Q4 verification).

## Phase 8: Lock the quarter

Run completeness gates (drafts must be zero) per `month-end-close.md` step 17 pattern, then:

```
update_account(resourceId: <CoA root>, lockDate: '2025-03-31')
```

---

## Common error classes and recovery

| Source | Error | Recovery |
|--------|-------|----------|
| Phase 1-5 (standalone) | Months not all closed | Months incomplete. Route to missing `month-end-close.md`. Run quarterly extras only once all 3 months are locked. |
| Q1 verification | Tax ledger ≠ sum of GST per invoice/bill | Likely tax-profile assignment errors. Audit each invoice / bill for correct tax profile. Quick Fix: `quick_fix_line_items(entity: 'invoices' \| 'bills', ...)` on the affected lines, since the tax profile sits on each line. |
| Q2 ECL journal | 422 on the allowance account id | `Allowance for Doubtful Debts` missing. Create via `create_account(name: 'Allowance for Doubtful Debts', code: <unused account code>, accountType: 'Current Asset')`. |
| Q3 | YTD accrual mismatches the monthly schedule | Likely a manual journal posted directly to Bonus Liability (outside the schedule). Audit `generate_general_ledger(accountResourceIds: [<Bonus Liability>], startDate: <FY-start>, endDate: <today>)`. |
| Q4 IC recon | Entity A IC Receivable ≠ Entity B IC Payable (sign-flipped) | See the difference table in `building-blocks.md` § Intercompany. Common causes: timing, FX confusion, posting skipped in one entity. |
| Q5 | Provision DRAFTs missing for the quarter | The unwinding schedule was not posted at provision setup. Recompute the unwinding from the current carrying amount and inputs (Q5 formula) and post the journals for the remaining periods into the capsule. |

---

## Cross-references

- `month-end-close.md`: Phase 1-5 invokes it 3×.
- `gst-vat-filing.md`: the Q1 detail.
- `year-end-close.md`: invokes this job 4× (one per quarter) in standalone annual close.
