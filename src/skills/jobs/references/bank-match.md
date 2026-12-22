# Bank Reconciliation Matcher

## Scenario

Your company has 150 unreconciled bank records and 400 cashflow transactions in the books. Manually matching them by amount, date, and description takes hours. The bank-match procedure below speeds this up: a 5-phase cascade algorithm that finds 1:1, N:1, 1:N, and N:M matches with confidence scores, leaving only genuinely unmatched items for manual review.

**Pattern:** Matching procedure you apply yourself; no connector operation runs it. In a terminal, `clio jobs bank-recon match --input <file>` runs it (see the jaz-cli skill). It produces match proposals for the bank reconciliation job.

**When to use this matcher:**
- Bank reconciliation catch-up with a large backlog of unreconciled items
- Monthly recon where you want to pre-match before reviewing
- Automated reconciliation pipelines (structured output, below)
- Investigating potential matches before committing them in Jaz

**When NOT to use this matcher:**
- Already reconciled: no unreconciled items to match
- Single-item matching: just search by amount and date manually
- Cross-entity matching: this operates within a single bank account

---

## Algorithm: 5-Phase Cascade

Each phase runs in order. Items matched in an earlier phase are removed from the pool before the next phase runs. This prevents double-matching.

### Phase 0: Normalize & Index

Converts all amounts to integer cents (eliminates floating-point issues), computes day offsets from a reference date, normalizes contact names and descriptions to lowercase tokens. Builds lookup indexes for fast matching.

### Phase 1: Exact 1:1 Hash Join

Finds perfect matches: same amount (to the cent), same contact name, same date. These are matched with `exact` confidence. Uses hash-based lookup for O(n) performance.

### Phase 2: Fuzzy 1:1 Greedy Assignment

For remaining items, scores every bank record against every candidate transaction using a weighted composite score:

| Signal | Weight | How It Works |
|--------|--------|-------------|
| **Text** | 0.55 | Cross-field similarity between contact/reference/description fields |
| **Date** | 0.30 | Exponential decay with 5-day half-life (14-day window default) |
| **Type** | 0.15 | Occam's razor: prefers simpler match types (1:1 over N:1) |

Amount must be within tolerance (default: $0.01). Pairs are assigned greedily (best score first) with a regret check: if a candidate is significantly better for another bank record, it skips and lets the better pairing win. Threshold: score >= 0.70 for strong 1:1 match.

**Confidence mapping:**
- `exact`: perfect amount + contact + date (Phase 1 only)
- `high`: score >= 0.70
- `medium`: score >= 0.40
- `low`: score < 0.40

### Phase 3: N:1 Subset-Sum (Multiple Transactions → One Bank Record)

A single bank record might represent several transactions batched together (e.g., a bank deposit covering 3 customer payments). This phase uses DFS with suffix-sum pruning to find subsets of transactions that sum to the bank record amount (within tolerance).

- Max subset size: configurable (default 5, max 10)
- Searches within same-direction candidates
- Scores the group using aggregate text similarity and average date proximity

### Phase 4: 1:N Reverse Subset-Sum (Multiple Bank Records → One Transaction)

The reverse case: a single transaction might correspond to multiple bank records (e.g., a payment was split across bank entries). Same DFS algorithm, reversed: finds subsets of bank records that sum to a transaction amount.

### Phase 5: N:M Two-Set Matching (Within Contact Groups)

For remaining unmatched items, groups bank records and transactions by contact name. Within each contact group, enumerates combinations where bank record subsets match transaction subsets (within tolerance). This catches complex split scenarios that Phases 3-4 miss.

---

## Running the matcher

No Jaz operation runs this cascade. First ask Jaz's own engine: `view_auto_reconciliation` (per entry, ids from `search_bank_records`, status `UNRECONCILED`). For the backlog it does not cover, or when it returns `{degraded:true}`, apply the five phases above yourself to the data in the Input Format, with these settings. In a terminal, the jaz-cli skill's matcher command runs it with the same settings.

### Settings

| Setting | Default | Description |
|--------|---------|-------------|
| input | (required) | Bank records + transactions, in the Input Format below |
| tolerance | 0.01 | Amount tolerance in functional currency |
| date window | 14 | Max days apart for matching candidates |
| max group | 5 | Max subset size for N:1/1:N/N:M (max: 10) |
| currency | null | Functional/reporting currency label |
| find all | false | Return all possible matches per record (analysis mode) |

---

## Input Format

```json
{
  "bankRecords": [
    {
      "id": "BR-001",
      "amount": 2500.00,
      "date": "2025-01-15",
      "contact": "Acme Corp",
      "reference": "TRF-88812",
      "description": "Payment for INV-001"
    }
  ],
  "transactions": [
    {
      "id": "TXN-001",
      "direction": "PAYIN",
      "amount": 2500.00,
      "date": "2025-01-14",
      "contact": "Acme Corporation",
      "reference": "INV-001",
      "type": "INVOICE_PAYMENT"
    }
  ],
  "options": {
    "tolerance": 0.01,
    "dateWindowDays": 14,
    "maxGroupSize": 5,
    "currency": "SGD"
  }
}
```

### Bank Record Fields

| Field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | Unique identifier (bank record resourceId) |
| `amount` | Yes | Signed amount (positive = cash-in, negative = cash-out) |
| `date` | Yes | Value date (YYYY-MM-DD) |
| `contact` | No | Counterparty name from bank feed |
| `reference` | No | Bank reference / description |
| `description` | No | Additional description text |
| `currency` | No | Transaction currency (for cross-currency matching) |

### Cashflow Transaction Fields

| Field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | Unique identifier (cashflow transaction resourceId) |
| `direction` | Yes | `PAYIN` (cash-in) or `PAYOUT` (cash-out) |
| `amount` | Yes | Absolute amount (always positive; direction indicates sign) |
| `date` | Yes | Value date (YYYY-MM-DD) |
| `contact` | No | Contact name from Jaz |
| `reference` | No | Document reference (e.g., INV-001) |
| `type` | No | Transaction type (e.g., INVOICE_PAYMENT, BILL_PAYMENT) |
| `currency` | No | Transaction currency |
| `crossCurrency` | No | True if this is a cross-currency transaction |

---

## Output Format

Produce your match proposals in this shape:

```json
{
  "type": "bank-match",
  "currency": "SGD",
  "inputs": {
    "recordCount": 150,
    "transactionCount": 400,
    "tolerance": 0.01,
    "dateWindowDays": 14,
    "maxGroupSize": 5
  },
  "matches": [
    {
      "matchType": "1:1",
      "confidence": "exact",
      "score": 1.0,
      "bankRecords": [{ "id": "BR-001", "amount": 2500.00, "date": "2025-01-15" }],
      "transactions": [{ "id": "TXN-001", "amount": 2500.00, "date": "2025-01-14" }],
      "bankTotal": 2500.00,
      "transactionTotal": 2500.00,
      "variance": 0.00,
      "signals": { "text": 0.85, "date": 0.92, "type": 1.00 },
      "reason": "Exact: amount $2,500.00, contact 'Acme Corp', date 2025-01-15"
    }
  ],
  "unmatchedRecords": [],
  "unmatchedTransactions": [],
  "summary": {
    "totalRecords": 150,
    "totalTransactions": 400,
    "matched1to1": 120,
    "matchedNto1": 15,
    "matched1toN": 5,
    "matchedNtoM": 2,
    "unmatchedRecordCount": 8,
    "unmatchedTransactionCount": 42,
    "matchRate": 0.947,
    "totalMatchedAmount": 485000.00,
    "totalUnmatchedAmount": 12500.00
  },
  "timing": {
    "phase0Ms": 2,
    "phase1Ms": 1,
    "phase2Ms": 8,
    "phase3Ms": 12,
    "phase4Ms": 6,
    "phase5Ms": 3,
    "totalMs": 32
  },
  "workings": "Bank Match Workings\n..."
}
```

### Match Types

| Type | Meaning | Example |
|------|---------|---------|
| `1:1` | One bank record matches one transaction | Single invoice payment |
| `N:1` | Multiple transactions match one bank record | Batch deposit (3 payments in 1 bank entry) |
| `1:N` | Multiple bank records match one transaction | Split payment (1 payment across 2 bank entries) |
| `N:M` | Multiple bank records match multiple transactions | Complex group match within a contact |

### Committing a match → route to the right reconcile tool

The matcher finds matches against transactions the org **already has**, so commit via the MATCH-EXISTING path, not create-new:

- A 1:1 (or N:1) match to an **existing open bill/invoice** at `exact` / `fuzzy-high` (≥0.85) confidence → **`reconcile_with_payments`** (send the matched transaction's `cashflowTransactionResourceId` in `businessTransactionPayments[]`). Do NOT use `reconcile_invoice_receipt`/`reconcile_bill_receipt`; those CREATE a duplicate.
- A 1:N match (several bank records → ONE existing open invoice, bill or credit note) → **`reconcile_match_to_transaction`** with all of the records' ids: one payment per record, all or nothing.
- A batch of high-confidence matches → **`reconcile_magic_match`** in one call.
- Only when the matcher finds NO existing transaction → create one (`reconcile_invoice_receipt`/`reconcile_bill_receipt` or `create_cash_*`).
- `fuzzy-medium` (0.70 to 0.85) / `nm-confident` → surface for confirmation before committing (checkpoint), don't auto-commit.

See `bank-recon.md` Step 4a for the full auto-commit-vs-checkpoint decision gate.

---

## Worked Example

**Setup:** A Singapore company reconciling their DBS Current account for January 2025. They have 5 unreconciled bank records and 8 cashflow transactions.

**Input (bank records):**
- BR-001: +$2,500.00 on Jan 15, "Acme Corp TRF"
- BR-002: -$800.00 on Jan 18, "Office Supplies"
- BR-003: +$5,200.00 on Jan 20, "CustomerX batch payment"
- BR-004: -$25.00 on Jan 31, "Monthly service charge"
- BR-005: +$3,000.00 on Jan 22, "CustomerY"

**Input (transactions):**
- TXN-001: PAYIN $2,500.00 on Jan 14, contact "Acme Corporation", ref "INV-001"
- TXN-002: PAYOUT $800.00 on Jan 17, contact "Staples SG", ref "BILL-015"
- TXN-003: PAYIN $2,200.00 on Jan 19, contact "CustomerX Pte Ltd", ref "INV-010"
- TXN-004: PAYIN $3,000.00 on Jan 19, contact "CustomerX Pte Ltd", ref "INV-011"
- TXN-005: PAYIN $3,000.00 on Jan 21, contact "CustomerY Ltd", ref "INV-020"

**Results:**

| Match | Type | Confidence | Bank | Txn | Reason |
|-------|------|-----------|------|-----|--------|
| 1 | 1:1 | exact | BR-001 ($2,500) | TXN-001 ($2,500) | Amount + contact match |
| 2 | 1:1 | high | BR-002 ($800) | TXN-002 ($800) | Amount match, date 1 day apart |
| 3 | N:1 | high | BR-003 ($5,200) | TXN-003 + TXN-004 ($2,200 + $3,000) | Batch deposit: 2 invoices = 1 bank entry |
| 4 | 1:1 | high | BR-005 ($3,000) | TXN-005 ($3,000) | Amount + contact match |

**Unmatched:** BR-004 ($25 service charge): no transaction in books. Create a cash-out journal for bank fees.

**Match rate:** 80% of records matched (4/5), 80% of matched amount.

---

## Cross-Currency Matching

When bank records and transactions are in different currencies, apply a wider tolerance based on FX variance:

- Default FX tolerance: 5% of the amount (`fxTolerancePct: 0.05`)
- Transactions flagged with `crossCurrency: true` get the wider tolerance
- If `exchangeRates` are provided in options, convert to functional currency for comparison

```json
{
  "options": {
    "currency": "SGD",
    "exchangeRates": { "USD": 1.35, "EUR": 1.45 },
    "fxTolerancePct": 0.05
  }
}
```

---

## Integration with Bank Recon Job

This matcher is designed to work as a pre-matching step in the bank recon job (`bank-recon.md`):

1. **Pull data:** Fetch unreconciled bank records (`search_bank_records`, status `UNRECONCILED`) + cashflow transactions (`search_cashflow_transactions`)
2. **Run matcher:** apply the five phases (Running the matcher, above) to the pulled data
3. **Review matches:** High/exact confidence matches can be auto-reconciled; medium/low need manual review
4. **Resolve unmatched:** Use Path B/C/D from the bank recon job for remaining items

**Batch size:** Phases 3-5 grow combinatorially with the max group size. When no local matcher is available and you apply the phases yourself, work in small batches (one account and one short date range at a time) and reconcile each batch before pulling the next.
