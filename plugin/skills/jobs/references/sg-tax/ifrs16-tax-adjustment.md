# IFRS 16 Lease Reversal for SG Tax

One of the most misunderstood adjustments in Singapore corporate tax. Under IFRS 16 (effective 1 Jan 2019), lessees no longer distinguish between operating and finance leases on the balance sheet. All leases (except short-term and low-value) are recognized as a right-of-use (ROU) asset and a lease liability. This changes what appears on the P&L, and the tax treatment must reverse it.

---

## The Problem

Under IFRS 16, the P&L shows two expenses for what used to be a single "rental expense":

| IFRS 16 P&L line | Nature |
|-------------------|--------|
| **ROU asset depreciation** | Straight-line over the lease term (or useful life if shorter) |
| **Interest on lease liability** | Front-loaded: higher in early years, declining over the lease term |

**Neither of these is tax-deductible in Singapore.** IRAS does not follow IFRS 16 for tax purposes. Instead, the **actual operating lease payments** remain the deductible expense, exactly as they were before IFRS 16 existed.

This means for every operating lease accounted under IFRS 16, you need three tax adjustments:

1. **Add back** the ROU depreciation (not deductible)
2. **Add back** the lease interest (not deductible)
3. **Deduct** the actual lease payments (the real deductible expense)

---

## The Fix (3 Steps)

### Step 1: Add back ROU depreciation

Find the total ROU asset depreciation charged to the P&L during the basis period.

**How to find it:**
- Scan the trial balance for accounts containing "Right-of-Use", "ROU", or "Lease Asset"
- The depreciation charge will be in an expense account, often under "Depreciation (ROU Assets)" or similar
- Cross-reference to the fixed asset summary if ROU assets are tracked there

**Maps to:** `addBacks.rouDepreciation`

### Step 2: Add back lease interest

Find the total interest expense on lease liabilities charged to the P&L.

**How to find it:**
- Scan for accounts containing "Lease Interest", "Lease Liability Interest", or "IFRS 16 Interest"
- This is separate from bank loan interest (which IS deductible)
- May be grouped under "Finance Costs" on the P&L; drill into the GL to isolate lease interest from other interest

**Maps to:** `addBacks.leaseInterest`

### Step 3: Deduct actual lease payments

Find the total cash payments made to lessors during the basis period.

**How to find it:**
- Scan bank/cash transactions for payments to the lessor
- Or look at the lease liability account movement: the cash payment portion reduces the liability
- Under IFRS 16 accounting, the payment is split: part reduces the lease liability (principal), part is interest expense. For tax, you deduct the **total payment** (principal + interest combined)

Call `generate_general_ledger` with `startDate: "2025-01-01"`, `endDate: "2025-12-31"`, `groupBy: "ACCOUNT"`, `accountResourceIds: ["<lease-liability-account-id>"]`, `limit: 1000`. The debits to the lease liability are the principal paid; add the lease interest from Step 2 for the total payment.

Alternatively, if the company maintains a lease schedule, the total annual payment is simply: monthly payment x 12 (or per the lease agreement).

**Maps to:** `deductions.actualLeasePayments`

---

## Net Effect

The net tax adjustment for IFRS 16 is:

```
Net adjustment = (ROU depreciation + Lease interest) - Actual lease payments
```

- **Early years:** Interest is front-loaded under IFRS 16. The sum of ROU depreciation + interest **exceeds** the actual lease payment. Net effect: a positive add-back (increases taxable income slightly).
- **Later years:** Interest declines. The sum of ROU depreciation + interest **is less than** the actual lease payment. Net effect: a net deduction (decreases taxable income slightly).
- **Over the full lease term:** The total ROU depreciation + total interest = total lease payments. The cumulative net adjustment is zero. It is purely a timing difference.

---

## Worked Example

**Scenario:** Office lease, $5,000/month, 36 months, 5% incremental borrowing rate (IBR).

### IFRS 16 initial measurement

```
Monthly payment:     $5,000
Lease term:          36 months
IBR:                 5% per annum (0.4167% per month)
PV of lease payments: $166,828.51 (this becomes both the ROU asset and lease liability)
```

**How the figure is found:** PV = payment × (1 − (1 + i)^−n) / i, with i = 5% / 12 and n = 36 (payments in arrears). For a lease in the `leases` register the figures are already there: `get_lease_schedule(resourceId, fromPeriod: 1, toPeriod: 36)` gives payment, interest, principal, depreciation and net book value by month and by year. A lease not yet on the books can be put there with `create_lease` (`discountRate` is % per month: 5% a year is 0.4167, entered to 4 decimals).

### Year 1 (months 1-12)

| Component | Amount |
|-----------|--------|
| ROU depreciation (straight-line over 36 months) | $55,609.50 ($166,828.51 / 3) |
| Lease interest (front-loaded, per amortization schedule) | $7,140.98 |
| **Total IFRS 16 P&L charge** | **$62,750.48** |
| Actual lease payments (12 x $5,000) | $60,000.00 |
| **Net tax adjustment (add-back)** | **$2,750.48** |

### Tax adjustment entries for Year 1

| Adjustment | Amount | Input field |
|------------|--------|-------------|
| Add back: ROU depreciation | $55,609.50 | `addBacks.rouDepreciation` |
| Add back: Lease interest | $7,140.98 | `addBacks.leaseInterest` |
| Deduct: Actual payments | $60,000.00 | `deductions.actualLeasePayments` |
| **Net effect on taxable income** | **+$2,750.48** | (increases CI in early years) |

### Year 2 (months 13-24)

| Component | Amount |
|-----------|--------|
| ROU depreciation | $55,609.50 |
| Lease interest (lower than Y1) | $4,436.61 |
| **Total IFRS 16 P&L charge** | **$60,046.11** |
| Actual lease payments | $60,000.00 |
| **Net tax adjustment** | **$46.11** |

### Year 3 (months 25-36)

| Component | Amount |
|-----------|--------|
| ROU depreciation | $55,609.51 |
| Lease interest (lowest year) | $1,593.90 |
| **Total IFRS 16 P&L charge** | **$57,203.41** |
| Actual lease payments | $60,000.00 |
| **Net tax adjustment (deduction)** | **($2,796.59)** |

### Cumulative check

| | Year 1 | Year 2 | Year 3 | Total |
|---|--------|--------|--------|-------|
| ROU depreciation | 55,609.50 | 55,609.50 | 55,609.51 | 166,828.51 |
| Lease interest | 7,140.98 | 4,436.61 | 1,593.90 | 13,171.49 |
| IFRS 16 total | 62,750.48 | 60,046.11 | 57,203.41 | 180,000.00 |
| Actual payments | 60,000.00 | 60,000.00 | 60,000.00 | 180,000.00 |
| Net adjustment | +2,750.48 | +46.11 | -2,796.59 | 0.00 |

Over the full term the adjustments net to zero: total lease payments of $180,000 = PV of $166,828.51 + $13,171.49 total interest. Interest is rounded to 2 dp each month, and the last month takes the rounding so the liability ends at exactly 0. A register lease enters the rate to 4 decimals (0.4167% a month), so its figures can differ from these by a few dollars.

---

## Questions for the Wizard

Ask these in sequence during Phase 3 (Step 10-11 of the wizard workflow):

1. **"Does the company have operating leases accounted under IFRS 16?"** If no, skip all three adjustments.

2. **"What is the total ROU asset depreciation for the year?"** Record as `addBacks.rouDepreciation`.

3. **"What is the total lease liability interest for the year?"** Record as `addBacks.leaseInterest`.

4. **"What are the total actual lease payments made during the year?"** Record as `deductions.actualLeasePayments`.

For leases kept in the `leases` register, prefill questions 2-4 instead of asking: `generate_leases_summary(primarySnapshotStartDate: <basis period start>, primarySnapshotEndDate: <basis period end>)` gives the period's interest and payments per lease, and `get_lease_schedule(resourceId)` gives each year's depreciation, interest and payment; confirm the figures with the user. For a lease kept outside the register, verify the user's figures by building the year's amortization yourself (opening liability × monthly rate = interest; payment − interest = principal) and show the rows.

---

## Short-Term and Low-Value Lease Exemptions

IFRS 16 provides two optional exemptions where lessees can continue to recognize lease payments as expenses on a straight-line basis (i.e., the old treatment):

| Exemption | Threshold | Tax effect |
|-----------|-----------|------------|
| **Short-term leases** | Lease term <= 12 months (no purchase option) | No IFRS 16 adjustment needed; the P&L expense IS the actual payment |
| **Low-value leases** | Underlying asset value <= ~US$5,000 when new | Same: no adjustment needed |

If the company has elected these exemptions for any leases, those leases do NOT need the three-step reversal. Only leases recognized under IFRS 16 (ROU asset + lease liability on balance sheet) need the adjustment.

---

## Common Mistakes

1. **Adding back ROU depreciation but forgetting to deduct actual payments.** This overstates taxable income by the full lease payment amount. The three adjustments work as a set; never apply only one or two.

2. **Including IFRS 16 lease interest in the general "depreciation" add-back.** Lease interest is a separate line item. It goes in `addBacks.leaseInterest`, not `addBacks.depreciation`.

3. **Double-deducting lease payments.** If the company accounts for short-term/low-value leases as P&L expenses (not IFRS 16), those payments are already deducted in accounting profit. Do NOT add them to `deductions.actualLeasePayments`; that field is ONLY for IFRS 16 leases where the actual payment is not on the P&L.

4. **Confusing ROU depreciation with regular fixed asset depreciation.** ROU assets are depreciated separately. Regular FA depreciation goes in `addBacks.depreciation`; ROU depreciation goes in `addBacks.rouDepreciation`. They are claimed differently: FA depreciation is replaced by capital allowances; ROU depreciation is replaced by actual lease payments.
