# Jaz API Error Catalog

> Errors met in live testing against the production Jaz API, with cause and fix, by endpoint.

---

## Error Response Format

All Jaz API errors follow this shape:

```json
{
  "error": {
    "error_type": "validation_error",
    "errors": ["human-readable message"],
    "error_details": [{ "attribute_name": "fieldName", "error_message": "specific issue" }]
  }
}
```

Common `error_type` values:
| error_type | HTTP Status | Meaning |
|-----------|-------------|---------|
| `validation_error` | 422 | Required field missing or invalid value |
| `invalid_request_body` | 400 | Malformed JSON or unexpected structure |
| `not_found` | 404 | Resource or endpoint doesn't exist |
| `internal_server_error` | 500 | Server-side issue (may be transient) |
| `mutation_error` | 422 | The change was refused; `errors` says why |

---

## Chart of Accounts Errors

### "Account Classification Type not found" (400)
**Cause**: `classificationType` value doesn't match one of the 23 valid values.
**Wrong values we tried**: `"Revenue"`, `"REVENUE"`, `"revenue"`, `"INCOME"`, `"OPERATING_REVENUE"`, `"Sales"`, `"Asset"`, `"ASSET"`, `"Operating Expenses"` (plural), `"Cost of Goods Sold"` (an account NAME; the type is `"Direct Costs"`)
**Fix**: Use the exact `accountType` values from GET response:
```
"Bank Accounts", "Cash", "Current Asset", "Non-current Asset", "Fixed Asset",
"Inventory", "Investment", "Goodwill", "Current Liability",
"Non-current Liability", "Shareholders Equity", "Operating Revenue",
"Other Revenue", "Discontinued Income", "Financing Income", "Investing Income",
"Direct Costs", "Operating Expense", "Other Expense", "Finance Cost",
"Investing Expense", "Income Tax Expense", "Discontinued Expense"
```
Or call `list_account_classifications`, authoritative for that organisation.
**Key insight**: `classificationType` in POST uses the same values as `accountType` from GET. NOT `accountClass` values (which are broader: Asset, Liability, Equity, Revenue, Expense).

### "ORGANIZATION_CHART_OF_ACCOUNT_DUPLICATED" (400)
**Cause**: Sending an account `name` that already exists in the org.
**Fix**: Fetch existing accounts first (`GET /chart-of-accounts`), skip names already present. A name match never updates: to change an existing account, send its `resourceId` in the bulk upsert row, or use `PUT /chart-of-accounts/:resourceId`. In `chart-of-accounts/bulk-upsert` this error is per row, in `failedRows[]`, and the other rows still commit (rule 141).

### Wrong wrapper field
**Cause**: Using `{ chartOfAccounts: [...] }` instead of `{ accounts: [...] }`.
**Fix**: Body must be `{ "accounts": [...] }`.

### Wrong currency field
**Cause**: Using `currencyCode` instead of `currency` in the POST body.
**Fix**: Use `currency` (not `currencyCode`) even though GET returns `currencyCode`.

---

## Contact Errors

### "phone must be a valid E.164 formatted phone number" (422)
**Cause**: Phone number has spaces, dashes, or wrong digit count.
**Wrong**: `"+65 6234 5678"`, `"+63 2 8876 5432"`, `"6591234567"` (no +)
**Fix**: Strict E.164: no spaces, no dashes, starts with `+`:
- SG landlines: `+65` + 8 digits → `"+6562345678"`
- SG mobile: `+65` + 8 digits → `"+6591234567"`
- PH mobile: `+63` + 10 digits → `"+639171234567"`
- PH landline: `+63` + 10 digits → `"+63288765432"` (area code included in 10 digits)
- US: `+1` + 10 digits → `"+12125550199"`
- If no valid phone, omit the field entirely (don't send empty string)

### "billingName is a required field" (422)
**Cause**: Missing `billingName` field in POST body.
**Fix**: Always include `billingName`; set it to same value as `name`.

---

## Tag Errors

### "tagName is a required field" (422)
**Cause**: Using an unrecognized field name in POST body.
**Fix**: POST body accepts either `{ "tagName": "Department: Sales" }` or `{ "name": "Department: Sales" }` (alias). Both work after the DX overhaul.

---

## Custom Field Errors

### "printOnDocuments is a required field" (422): missing printOnDocuments
**Cause**: Missing the required `printOnDocuments` field. It is not defaulted server-side.
**Fix**: Always include `printOnDocuments: false` (or `true`) in POST body. `create_custom_field` now sends `false` when you omit it, so this only bites a direct API caller.
**Note**: recorded here as a 400 "Invalid request body" until 2026-09-02, when a live probe returned `422 validation_error` with the field named. Either the API tightened or the original entry generalised from a different malformed body; the 422 is what it returns today.
```json
{ "name": "PO Number", "printOnDocuments": false, "appliesTo": { "invoices": true } }
```

### Custom field `appliesTo` (re-probed 2026-09-02)
Send `appliesTo` as an OBJECT (`{ "invoices": true, "bills": true }`): it sets `applyToSales`/`applyToPurchase` to `SHOW`. Omitted, every `applyTo*` stays `NULL` and the field shows on nothing. An ARRAY (`["INVOICE"]`) is likely the source of the old 400. `type`, `fieldType`, `entityType`, `datatypeCode` and `options` are dropped (always plain TEXT; no NUMBER/DATE/DROPDOWN field). `format` controls it: `CUSTOM` (default) = free text, `ALL_*` = a picklist of that population.
```json
{ "name": "PO Number", "printOnDocuments": false, "appliesTo": { "invoices": true, "bills": true } }
```

---

## Invoice / Bill Errors

### "lineItems[0].accountResourceId is required if [saveAsDraft] is false" (422)
**Cause**: `saveAsDraft` defaults to `false`. If omitted or explicitly `false`, line items must have `accountResourceId`.
**Fix**: Either:
1. Include `accountResourceId` on every line item (preferred; needs CoA resolved first)
2. Use `saveAsDraft: true` to create a draft (user finalizes)

### "contactResourceId is a required field" (422)
**Cause**: Missing contact reference.
**Fix**: Ensure the contacts step ran successfully and the template contact index maps to a created contact ID.

### Cascading failures from CoA
**Symptom**: Invoices/bills fail because `accountResourceId` couldn't be resolved.
**Root cause**: CoA step failed → items step failed → invoices/bills fail (no account to assign).
**Fix**: Ensure CoA step succeeds first. Key CoA IDs by both `name` AND `code` (templates reference by code like `"4000"`).

---

## Payment Errors

### Bill payments: collected fees
`TransactionFeeCollected` is not supported on bill payments, only on invoice payments.

### Various field errors (422): payments require 6 specific fields
**Cause**: Using wrong field names. Common mistakes:
- `amount` instead of `paymentAmount`
- `paymentDate` instead of `valueDate`
- `bankAccountResourceId` instead of `accountResourceId`
- Missing `transactionAmount`, `paymentMethod`, or `reference`

**Fix**: Payments require ALL 6 fields:
```json
{ "payments": [{
  "paymentAmount": 100,
  "transactionAmount": 100,
  "accountResourceId": "bank-uuid",
  "paymentMethod": "BANK_TRANSFER",
  "reference": "PAY-001",
  "valueDate": "2026-02-08"
}] }
```

**Cross-currency**: `paymentAmount` = bank account currency (actual cash), `transactionAmount` = transaction document currency (invoice/bill/credit note; applied to balance). For same-currency, both equal. For FX (e.g., USD invoice, SGD bank at 1.35): `paymentAmount: 1350`, `transactionAmount: 1000`.

### INSUFFICIENT_BALANCE_ON_SALE (422): FX payment field swap
**Cause**: Swapping `paymentAmount` and `transactionAmount` in cross-currency payments. If `transactionAmount` exceeds the invoice balance, this error is thrown.
**Fix**: `transactionAmount` = transaction document currency amount (invoice/bill/credit note; must not exceed balance). `paymentAmount` = bank currency amount (the cash).
```json
// WRONG; transactionAmount (1350) exceeds USD invoice balance (1000):
{ "paymentAmount": 1000, "transactionAmount": 1350, ... }

// CORRECT; transactionAmount (1000) matches USD invoice, paymentAmount (1350) is SGD cash:
{ "paymentAmount": 1350, "transactionAmount": 1000, ... }
```

### Missing array wrapper
**Cause**: Sending flat payment object instead of wrapped in `payments` array.
**Fix**: Always wrap: `{ "payments": [{ ... }] }`, even for a single payment.

---

## Currency Errors

### 404 on rate endpoints: MALFORMED PATH (common mistake)
**Cause**: Omitting the currency code, or using singular `rate` instead of `rates`.
**Endpoints that 404 (wrong paths)**:
- `/api/v1/organization/currencies/rates` → 404 (no currency code)
- `/api/v1/organization/currencies/USD/rate` → 404 (singular)
- `/api/v1/organization/currencies/{id}/rate` → 404 (singular)
**Fix**: Rate endpoints live under the nested `/organization/currencies` family. The older
hyphenated `/organization-currencies/...` rate paths still resolve but are
**superseded**; use the nested form.

### "Cannot set rate for organization base currency" (400)
**Cause**: Trying to POST/PUT a rate for the org's base currency (e.g., SGD for a Singapore org).
**Fix**: Only set rates for non-base currencies. GET also returns 400: `"Cannot lookup rate for organization base currency"`.

### "rate must be greater than 0" (422)
**Cause**: Sending `rate: 0` or a negative rate.
**Fix**: Rate must be a positive number (> 0). Very small values like `0.0001` are accepted.

### "rateApplicableFrom does not match the 2006-01-02 format" (422)
**Cause**: Using ISO datetime (e.g., `"2026-02-10T00:00:00Z"`) instead of date-only format.
**Fix**: Use `YYYY-MM-DD` format only: `"rateApplicableFrom": "2026-02-10"`.

### "Invalid date range" / INVALID_DATE_RANGE (422)
**Cause**: `rateApplicableTo` is before `rateApplicableFrom`.
**Fix**: Ensure `rateApplicableTo` is after `rateApplicableFrom`, or omit `rateApplicableTo` entirely.

### Rates appear inverted (wrong direction)
**Cause**: POSTing a sourceToFunctional rate (1 foreign = X base) as the `rate` field, which expects functionalToSource (1 base = X foreign). You do not have to do this by hand: pass your figure as-is with `rateDirection` (`FUNCTIONAL_TO_SOURCE` | `SOURCE_TO_FUNCTIONAL`), which the rate-table endpoints accept natively. Omitting it means `FUNCTIONAL_TO_SOURCE`. See SKILL.md Rule 49.
**Symptom**: UI shows "1 SGD = 0.0088 JPY" instead of "1 SGD ≈ 111 JPY", the reciprocal of what you intended.
**Fix**: Either declare the direction and send your figure as-is (`rate: 0.009, rateDirection: "SOURCE_TO_FUNCTIONAL"`), or invert before POSTing: if your data says "1 JPY = 0.009 SGD", POST `rate: 111.11` bare. Declaring is preferred; a wrong inversion is silent and wrong by rate².

### Wrong body format for enabling
**Cause**: Using `{ currencyCode: "USD" }` instead of array format.
**Fix**: `{ "currencies": ["USD", "EUR"] }` (array of ISO code strings).

---

## FX (Foreign Currency) Errors

### `currencyCode` string silently ignored (NO ERROR, major gotcha)
**Cause**: Using `currencyCode: "MYR"` (string) on invoice/bill creation for a foreign currency transaction.
**Behavior**: 201, but `currencyCode` is ignored: the invoice is booked in the base currency at 1:1, with no error.
**Fix**: MUST use the `currency` OBJECT form:
```json
// WRONG; silently ignored, invoice created in base currency (SGD):
{ "contactResourceId": "uuid", "currencyCode": "MYR", "lineItems": [...] }

// WRONG; string causes "Invalid request body" (400):
{ "contactResourceId": "uuid", "currency": "MYR", "lineItems": [...] }

// CORRECT; object form, platform rate (no rate for the date: 422, below):
{ "contactResourceId": "uuid", "currency": { "sourceCurrency": "MYR" }, "lineItems": [...] }

// CORRECT (object form with custom rate):
{ "contactResourceId": "uuid", "currency": { "sourceCurrency": "MYR", "exchangeRate": 3.15 }, "lineItems": [...] }
```

**Rate sources in response** (inspect `currencyExchange.rateSource`):
- `rateSource: "EXTERNAL"`, `providerName: "FRANKFURTER"`: auto-fetched from ECB
- `rateSource: "INTERNAL_TRANSACTION"`, `providerName: "CUSTOM"`: user-specified `exchangeRate`
- `rateSource: "INTERNAL_ORG"`: org-level rate (set via `/organization/currencies/:code/rates`)

### "no exchange rate available for USD on that date. Send currency.exchangeRate to set one." (422)
**Cause**: No org or platform rate for that date: refused (422); send exchangeRate. Common on back-dated imports; nothing is written; the message names the caller's rate field (`currency.exchangeRate`, `journalEntries[].exchangeRate`).
**Fix**: Send that field, or set an organization rate for the date. A conversion takes no rate: change `valueDate` or set an organization rate.

### "Invalid request body" (400): `currency` as string
**Cause**: Using `currency: "USD"` (string) instead of object form.
**Fix**: Use object form `currency: { sourceCurrency: "USD" }` or `currency: { sourceCurrency: "USD", exchangeRate: 0.74 }`.

---

## Date Format Errors

### "does not match 2006-01-02 format" (422): wrong date format on bill payments
**Cause**: Sending ISO datetime (e.g., `"2026-02-08T00:00:00Z"`) or epoch milliseconds instead of `YYYY-MM-DD`.
**Fix**: All dates must be `YYYY-MM-DD` strings (e.g., `"2026-02-08"`).
```json
// WRONG:
{ "valueDate": "2026-02-08T00:00:00Z" }    // ISO datetime rejected
{ "valueDate": 1770508800000 }              // epoch ms rejected

// CORRECT:
{ "valueDate": "2026-02-08" }               // YYYY-MM-DD string
```

**Note**: The OAS may declare some date fields as `integer/int64` (e.g., cash journals), but `YYYY-MM-DD` strings work in practice. production clients sends all dates as `YYYY-MM-DD` via Python `date` type.

---

## CoA Code Mapping Errors

### Account lookup fails because codes don't match template
**Cause**: Pre-existing accounts may have different codes than templates. For example:
- "Cost of Goods Sold" = code 310 in the API, but code 5000 in template
- "Accounts Receivable" = `code: null` in the API
**Fix**: Map template accounts to resource IDs via **name matching**, not code matching. Resource IDs are the universal identifier.
```typescript
// Key the map by name only: a template code can belong to a different account here.
ctx.coaIds[acct.name] = acct.resourceId;
```

---

## Scheduler Errors

### "bill.saveAsDraft is a required field" (422) / "invoice.saveAsDraft is a required field"
**Cause**: Transaction data sent flat instead of wrapped in type key.
**Wrong**:
```json
{ "repeat": "MONTHLY", "startDate": "...", "contactResourceId": "...", "saveAsDraft": false }
```
**Fix**: Wrap in `invoice` or `bill` key:
```json
{ "repeat": "MONTHLY", "startDate": "...", "invoice": { "contactResourceId": "...", "saveAsDraft": false, ... } }
```

### INVALID_SALE_STATUS (422) / INVALID_PURCHASE_STATUS (422)
**Cause**: Scheduled invoice/bill has `saveAsDraft: true` on the wrapped document.
**Fix**: Scheduled transactions MUST use `saveAsDraft: false`. This means every line item needs `accountResourceId`.
```json
// WRONG (causes INVALID_SALE_STATUS):
{ "repeat": "MONTHLY", "invoice": { "saveAsDraft": true, ... } }

// CORRECT:
{ "repeat": "MONTHLY", "invoice": { "saveAsDraft": false, "lineItems": [{ "accountResourceId": "uuid", ... }] } }
```

### Scheduler defaults to ONE_TIME
**Cause**: Using `frequency` or `interval` instead of `repeat` for the recurrence field.
**Fix**: The creation field is `repeat` (NOT `frequency` or `interval`). Both `frequency` and `interval` are silently ignored, defaulting to ONE_TIME.
```json
// WRONG (creates ONE_TIME schedule):
{ "frequency": "MONTHLY", ... }
{ "interval": "MONTHLY", ... }

// CORRECT (creates MONTHLY schedule):
{ "repeat": "MONTHLY", ... }
```

---

## Bank Record Errors

### Bank record creation

Two methods for creating bank records:

**Method 1: JSON POST** (programmatic)
`POST /api/v1/bank-records/:accountResourceId` with `{ records: [{amount, transactionDate, description?, payerOrPayee?, reference?}] }`. Returns `{ data: { errors: [] } }` on success. 1-100 records per call.

**Method 2: Multipart import** (file upload)
```
POST /api/v1/magic/importBankStatementFromAttachment
Content-Type: multipart/form-data

Fields:
  - sourceFile: CSV/OFX bank statement file (NOT "file")
  - accountResourceId: UUID of the bank account CoA entry (NOT "bankAccountResourceId")
  - businessTransactionType: "BANK_STATEMENT"
  - sourceType: "FILE" (valid values: URL, FILE)
```

**Amount rules**: For JSON POST, positive = cash-in, negative = cash-out. Dates in YYYY-MM-DD format. `accountResourceId` must be a bank-type CoA account.

---

## Report Errors

### "endDate is a required field" (422): trial balance
**Cause**: Missing `endDate` in trial balance request.
**Fix**: Always include both `startDate` and `endDate`:
```json
{ "startDate": "2025-11-10", "endDate": "2026-02-08" }
```

### "primarySnapshotDate is a required field" (422): balance sheet
**Cause**: Using `endDate` instead of `primarySnapshotDate` for balance sheet.
**Fix**: Balance sheet uses `primarySnapshotDate`:
```json
{ "primarySnapshotDate": "2026-02-28" }
```

### "primarySnapshotDate / secondarySnapshotDate is a required field" (422): P&L
**Cause**: Using `startDate`/`endDate` instead of snapshot dates for profit & loss.
**Fix**: P&L uses `primarySnapshotDate` and `secondarySnapshotDate`:
```json
{ "primarySnapshotDate": "2026-02-28", "secondarySnapshotDate": "2026-01-01" }
```

### "groupBy is a required field" (422): general ledger
**Cause**: Missing required `groupBy` field.
**Fix**: Include `groupBy: "ACCOUNT"` along with date fields:
```json
{ "startDate": "2026-01-01", "endDate": "2026-02-28", "groupBy": "ACCOUNT" }
```

### REPORT_TOO_LARGE (422): general ledger
**Cause**: The ledger has more rows than one response can hold: 82,727 without `limit`. The message names the limit that applied.
**Fix**: Choose a shorter period or add filters. Paging does not reach the end of such a ledger: the highest `offset` is 65536. Do not retry the same request.

### ANALYSIS_BUSY (503): large reports
**Cause**: Other large reports are running.
**Fix**: Wait for the `Retry-After` seconds, then send the same request again.

### 500 after 60 seconds: general ledger
**Cause**: The report or export took longer than 60 seconds to make. `clio reports generate general-ledger` and `generate_general_ledger` stop waiting after 30 seconds, so there it is a timeout, not a 500.
**Fix**: Choose a shorter period or add filters. The export takes no filters.

### "primaryStartDate / primaryEndDate is a required field" (422): cashflow
**Cause**: Using `primarySnapshotDate` or `startDate`/`endDate` for cashflow report.
**Fix**: Cashflow uses `primaryStartDate`/`primaryEndDate`:
```json
{ "primaryStartDate": "2026-01-01", "primaryEndDate": "2026-02-28" }
```

### "reportDate is a required field" (422): cash-balance
**Cause**: Using `startDate`/`endDate` for cash-balance report.
**Fix**: Cash-balance uses single `reportDate` field:
```json
{ "reportDate": "2026-02-28" }
```

### "endDate is a required field" (422): ar-report / ap-report
**Cause**: Using `primarySnapshotDate` for AR/AP reports.
**Fix**: AR/AP reports use `endDate`:
```json
{ "endDate": "2026-02-28" }
```

### "startDate is a required field" (422): ar-summary / ap-summary
**Cause**: Missing `startDate` for summary reports.
**Fix**: AR/AP summary reports use `startDate` + `endDate`:
```json
{ "startDate": "2026-01-01", "endDate": "2026-02-28" }
```

### "primarySnapshotStartDate / primarySnapshotEndDate is a required field" (422): equity-movement
**Cause**: Using other date field names for equity movement report.
**Fix**: Equity movement uses `primarySnapshotStartDate`/`primarySnapshotEndDate`:
```json
{ "primarySnapshotStartDate": "2026-01-01", "primarySnapshotEndDate": "2026-02-28" }
```

### Data export field names differ from generate-reports
**Cause**: Assuming data exports use the same field names as generate-reports.
**Fix**: Data exports generally use simpler names: P&L export uses `startDate`/`endDate` (NOT `primarySnapshotDate`/`secondarySnapshotDate`). AR export uses `endDate`.

---

## Order Errors

### ORDER_PLAN_LIMIT_REACHED
**Cause**: Free and Essentials without Orders: 50 of each order type (Basic Comply: none); one at the cap blocks all four. Voided and deleted records count.
**Fix**: Do not retry; the organization upgrades. Existing orders still convert and link.

### VOID_NOT_ALLOWED (voiding a quote, request or order)
**Cause**: A live order is linked to the quote/request, or a live invoice/bill (drafts too) to the order, whatever the message says.
**Fix**: Void or unlink it first.

### INVOICE_LINKED_TO_MANY_ORDERS / BILL_LINKED_TO_MANY_ORDERS
**Cause**: An unlink or another order on a document linked to several orders.
**Fix**: Leave the order field out; change the split in the app.

---

## Item Errors

### "appliesToSale is required if [salePrice saleAccountResourceId saleTaxProfile] is present" (422)
**Cause**: Missing `appliesToSale: true` when sale-related fields are set.
**Fix**: When creating items with sale fields, MUST include `appliesToSale: true` AND `saleItemName`.
```json
// WRONG (missing appliesToSale and saleItemName):
{ "internalName": "Widget", "salePrice": 25.00, "saleAccountResourceId": "uuid" }

// CORRECT:
{ "internalName": "Widget", "itemCode": "WDG-001", "appliesToSale": true, "saleItemName": "Widget", "salePrice": 25.00, "saleAccountResourceId": "uuid" }
```
Same pattern for purchase side: `appliesToPurchase: true` + `purchaseItemName` required when purchase fields present.

### "itemCode is a required field" (422)
**Cause**: Missing `itemCode` in item creation.
**Fix**: `itemCode` is always required. It's the unique SKU/code for the item.

### POST /items/search: now available
`POST /items/search` is now available with the standard search filter syntax. Previously returned 404.

### "CoA ref 'XXXX' not found"
**Cause**: Template references CoA account by code (e.g., `"4000"`) but the lookup map only has entries keyed by name.
**Fix**: Reference accounts in the template by name (or resourceId), and key the CoA ID map by `name` only. Do not add code-keyed entries: a template code can belong to a different account in this organization, so the lookup resolves to the wrong ledger account.
```typescript
ctx.coaIds[acct.name] = acct.resourceId;
```

---

## Inventory Item Errors

### ITEM_UNIT_EMPTY_ERROR (422)
**Cause**: Missing `unit` field on inventory item creation.
**Fix**: Include `unit` (string, e.g., `"pcs"`, `"box"`, `"kg"`). The field is `unit` (NOT `itemUnit`, `unitName`, or `measurementUnit`).

### "costingMethod must be one of [FIXED WAC]" (422)
**Cause**: Invalid costing method value.
**Fix**: Must be `"FIXED"` or `"WAC"` (NOT `"FIXED_COST"` or `"AVERAGE"`).

### INVALID_ACCOUNT_TYPE_INVENTORY (422)
**Cause**: `purchaseAccountResourceId` (or another account field) points to a non-Inventory CoA account.
**Fix**: For inventory items, `purchaseAccountResourceId` MUST point to a CoA account with `accountType: "Inventory"` (NOT Direct Costs). Check CoA accounts via `GET /chart-of-accounts` and find one with `accountType: "Inventory"`.

### INVALID_COST_PRICE (422)
**Cause**: `costingMethod: "FIXED"` without a cost: a Fixed Cost item needs a purchase price of 0 or more.
**Fix**: Send `purchaseItemPrice` (MCP/CLI `purchasePrice`). Never switch to WAC to dodge it: the costing method cannot change later.

### CANNOT_CHANGE_COSTING_METHOD_FOR_INVENTORY_ITEM (row failure in an items bulk-upsert job)
**Cause**: A row changes a saved inventory item's `costingMethod`.
**Fix**: Leave it out or send the saved value; only that row fails.

---

## Cash Transfer Errors

### "cashOut is a required field" / "cashIn is a required field" (422)
**Cause**: Using flat fields `fromAccountResourceId`/`toAccountResourceId`/`amount` instead of sub-objects.
**Fix**: Cash transfers use `cashOut`/`cashIn` sub-objects:
```json
// WRONG:
{ "fromAccountResourceId": "uuid", "toAccountResourceId": "uuid", "amount": 500 }

// CORRECT:
{ "cashOut": { "accountResourceId": "uuid-from", "amount": 500 }, "cashIn": { "accountResourceId": "uuid-to", "amount": 500 } }
```

---

## Credit Note Refund Errors

### "refunds is a required field" (422)
**Cause**: Using `payments` wrapper instead of `refunds`.
**Fix**: CN refunds use `refunds` wrapper (NOT `payments`):
```json
// WRONG:
{ "payments": [{ "paymentAmount": 75, "paymentMethod": "BANK_TRANSFER", ... }] }

// CORRECT:
{ "refunds": [{ "refundAmount": 75, "refundMethod": "BANK_TRANSFER", "transactionAmount": 75, "accountResourceId": "uuid-bank", "reference": "REF-001", "valueDate": "2026-02-09" }] }
```

### "refunds[0].refundAmount / refundMethod is a required field" (422)
**Cause**: Using `paymentAmount`/`paymentMethod` instead of `refundAmount`/`refundMethod`.
**Fix**: Use `refundAmount` and `refundMethod` (NOT `paymentAmount`/`paymentMethod`).

---

## Bookmark Errors

### "items is a required field" (422)
**Cause**: Sending flat `name`/`url` instead of `items` array wrapper.
**Fix**: Bookmarks use `items` array:
```json
// WRONG:
{ "name": "My Bookmark", "url": "https://example.com" }

// CORRECT:
{ "items": [{ "name": "My Bookmark", "value": "https://example.com", "categoryCode": "GENERAL_INFORMATION", "datatypeCode": "LINK" }] }
```

### "items[0].categoryCode must be one of [...]" (422)
**Cause**: Invalid category code value.
**Fix**: Must be one of: `AUDIT_AND_ASSURANCE`, `BANKING_AND_FINANCE`, `BUDGETS_AND_CONTROLS`, `EMPLOYEES_AND_PAYROLL`, `EXTERNAL_DOCUMENTS`, `GENERAL_INFORMATION`, `OWNERS_AND_DIRECTORS`, `TAXATION_AND_COMPLIANCE`, `WORKFLOWS_AND_PROCESSES`.

### "items[0].datatypeCode must be one of [...]" (422)
**Cause**: Invalid datatype code.
**Fix**: Must be one of: `TEXT`, `NUMBER`, `BOOLEAN`, `DATE`, `LINK`.

---

## Scheduled Journal Errors

### "schedulerEntries is a required field" (422)
**Cause**: Using nested `journal` wrapper (like scheduled invoices/bills) instead of flat structure.
**Fix**: Scheduled journals use FLAT structure with `schedulerEntries`:
```json
// WRONG (nested like invoices/bills):
{ "repeat": "MONTHLY", "journal": { "journalEntries": [...] } }

// CORRECT (flat with schedulerEntries):
{ "reference": "JNL-001", "valueDate": "2026-03-01", "saveAsDraft": false, "schedulerEntries": [...], "repeat": "MONTHLY", "startDate": "2026-03-01", "endDate": "2026-12-01" }
```

---

## Custom Field PUT Errors

### 500 Internal Server Error on PUT (known bug)
**Cause**: Validation requires `appliesTo.invoices`, `appliesTo.bills`, `appliesTo.customerCredits`, `appliesTo.supplierCredits`, `appliesTo.payments`, but the endpoint 500s even with correct payload.
**Workaround**: Cannot update custom fields via API. Delete and recreate instead.

---

## Contact Group PUT Errors

### PUT updates in place (no longer a 500)
`PUT /contact-groups/:id` used to answer 500. Re-probed live 2026-09-02, it answered 200 and applied the change (rule 46). Update the group with PUT; deleting and recreating it gives it a new `resourceId`.

---

## Fixed Assets Errors

### 422 Invalid date format
**Cause**: `depreciationStartDate` or `purchaseDate` not in `YYYY-MM-DD` format.
**Fix**: Use ISO date strings: `"purchaseDate": "2025-01-15"`, `"depreciationStartDate": "2025-02-01"`.

---

## Catalogs POST Errors

### POST works; the response has no resourceId
`POST /catalogs` returned 201 on a live probe 2026-09-23 (it used to 500). The item `unit` is optional: a null unit means "use the item's own unit".
**Field names**:
- `catalogName` (NOT `name`)
- `items` array with objects: `{ itemResourceId, itemName, price }` (NOT `itemResourceIds` flat array)
**Response**: `{ createdCatalogs, createdCatalogItems, createContactGroups }` counts, no resourceId. Find the new catalog with `search_catalogs` by `catalogName`.

---

## Subscriptions Errors

### Create without `proratedConfig`
**Cause**: `proratedConfig` is required on `POST /scheduled/subscriptions`. It is NOT required on `PUT /scheduled/subscriptions/:id`: measured 2026-09-24, an update carrying `invoice` and no `proratedConfig` succeeded, and adding `proratedConfig` did not rescue an update without `invoice` (see the next entry).
**Fix**: On create, include `proratedConfig: { proratedAdjustmentLineText: "Prorated adjustment" }` (Clio does this for you). On update, send it only to amend proration.

### 422 GENERAL_ERROR "Internal Server Error" on update: missing `invoice` template
**Cause**: `PUT /scheduled/subscriptions/:id` without `invoice` fails for every body (endDate alone, endDate + startDate + repeat, repeat alone), with or without `proratedConfig`. Measured on 2026-09-24.
**Fix**: Send the full `invoice` template in the create shape (reference, valueDate, dueDate as YYYY-MM-DD, contactResourceId, lineItems with accountResourceId). The template GET returns (`data`) is in a different shape (`discount` object, `organizationAccountResourceId`, RFC3339 dates, `billFrom` without `billingAddress`) and is rejected if sent back as is. `update_subscription` / `clio subscriptions update` refuse locally without it.

### Update without `status` activates a paused subscription
**Cause**: `PUT /scheduled/subscriptions/:id` with no `status` turned an INACTIVE subscription ACTIVE (measured 2026-09-24). An ACTIVE subscription generates invoices.
**Fix**: Always send `status`. `update_subscription` / `clio subscriptions update` read and restate the stored status when you omit it, and refuse the update if that read fails.

### 422 on cancel: wrong method or missing fields
**Cause**: Cancel endpoint is **PUT** `/scheduled/cancel-subscriptions/:id` (not POST). Requires body: `{ cancelDateType, proratedAdjustmentLineText, resourceId }`. Empty `{}` returns 422.
**Fix**: Use PUT with required fields. `cancelDateType`: `END_OF_CURRENT_PERIOD` (default), `END_OF_LAST_PERIOD`, `CUSTOM_DATE`.

### Cannot delete ACTIVE subscription
**Cause**: `DELETE /scheduled/subscriptions/:id` fails if subscription status is ACTIVE.
**Fix**: Cancel first, then delete.

---

## Deposits Errors

### 404 on `POST /deposits`: CORRECT and expected
**Cause**: There is no deposits entity, by design. `POST /deposits` 404s, and so do
`/customer-deposits`, `/supplier-deposits`, `/cash-in` and `/cash-out`. Nothing is broken and
nothing is missing: a deposit is not a document.
**Fix**: Post against a **deposit-flagged Chart of Accounts account** instead. The account
carries `depositContactType` = `CUSTOMER` or `SUPPLIER`; a deposit is then an ordinary
transaction on it.
- Top up: `POST /journals`, `POST /cash-in-entries`, `POST /cash-out-entries` (one leg on the flagged account).
- Draw down against an invoice or bill: `POST /invoices/:resourceId/payments` or `POST /bills/:resourceId/payments` with `accountResourceId` = the flagged account and `paymentMethod: OTHER` (Rule 80).
- Read movements: `POST /cashflow-transactions/search` on that account.

**The flag is set with `PUT /deposit-accounts`** and listed with
`GET /deposit-accounts?depositContactType=CUSTOMER|SUPPLIER`. `depositContactType` is not on any
chart-of-accounts model, so `POST /chart-of-accounts` cannot create a deposit account: create the
account, then flag it. Full model: SKILL.md Rule 47a, jaz-api-reference `endpoints-banking-magic.md` → Deposits, `feature-glossary.md` → Deposits.

### 422 on `PUT /deposit-accounts`
The request is applied as one change, so one bad entry refuses all of them and the error names
every bad account: not found in the organization, inactive, a control account, a Bank Accounts,
Cash or Inventory account, or the wrong class (`CUSTOMER` needs a liability, `SUPPLIER` an
asset). A missing `depositContactType` key, or a flag without `restrictPaymentOverdraft`, is a
422 too. Fix the named accounts and send the whole request again.

**`/cash-entries` is NOT a 404 path**; an earlier version of this note listed it. A bare
`POST /cash-entries` does not exist, but the prefix is live:
`DELETE /cash-entries/:resourceId`, `POST /cash-entries/bulk-upsert` and
`POST /cash-entries/bulk-delete` all exist. Single cash entries are created at
`POST /cash-in-entries` / `POST /cash-out-entries`.

---

## Inventory Adjustments Errors

### 404: Endpoint does not exist
**Cause**: `POST /inventory/adjustments` returns 404. Also tested: `/inventory-adjustments`, `/inventory-items/:id/adjustments`, `/items/:id/inventory-adjustments`; all 404. None of the four is registered; there is no stock-adjustment write path at any spelling.
**Note**: The whole inventory surface is `POST|GET /inventory-items`, `GET /inventory-item-balance/:resourceId` and `GET /inventory-balances/:balanceStatus` (balances across items: `ALL`, `AVAILABLE` or `FULLY_DRAWN`, Rule 97). Inventory items can be created, and stock moves as a side effect of a transaction carrying the item, but quantity cannot be written directly. See jaz-api-reference `endpoints-master-data.md` → Inventory.

---

## Attachments Errors

### "Invalid file type" (400)
**Cause**: Uploading `text/plain` files to `POST /:type/:id/attachments`.
**Fix**: API only accepts PDF and image types. Use `application/pdf` or `image/png`. The multipart field name must be `file` (NOT `sourceFile`).

### "attachmentType is not supported on bills" (400)
**Cause**: Sending the `attachmentType` form field to `POST /:type/:id/attachments` on a record type that does not take it. The message names the record type.
**Fix**: Only invoices, customer credit notes, sale quotes, sale orders, purchase orders and purchase requests take `attachmentType`. Leave the field out on every other record type.

---

## Jaz Magic / Document-Source Errors

### A local path silently fails at every spelling
**Cause**: Treating `sourceURL` (or an MCP `file.download_url`, or `classify_documents`'s `source`) as somewhere to put a path on the calling machine: `/mnt/user-data/uploads/Archive.zip`, `/tmp/invoice.pdf`, `C:\Users\...`. The server FETCHES the source; it does not receive bytes through these fields. A path visible only to the caller is not a URL the server can open, so it fails no matter how it is written.
**Note**: This is the same class as the inventory-adjustment endpoints; the thing being reached for does not exist at any spelling, so re-spelling never helps. Four consecutive re-tries of the same path in different shapes is the signature.
**Fix**: Pick a route that actually delivers the bytes or a reachable address:
- **FILE mode**: send the bytes yourself: `sourceType: "FILE"` with a `sourceFile` multipart blob (see Rule 58/59).
- **Share link**: Dropbox / Google Drive / OneDrive, or any public https URL.
- **Attach it to the conversation**: on MCP surfaces the host then populates `file` itself. Never author that object by hand.
- **Local folder or `.zip`**: valid for `classify_documents` ONLY when the client is running on the caller's own machine, not on a hosted server.

### "The file reference has no fetchable https download_url"
**Cause**: A `file` object was constructed by the caller rather than supplied by the host, usually with a sandbox path in `download_url`.
**Fix**: Omit `file` entirely when the user attached nothing, and pass `sourceUrl` instead (the Magic uploads have no attachment-id source). `file` is host-populated; there is no way to synthesize one.

---

## Journal Errors

### Multi-currency journals: `currency` object
Journals support a top-level `currency` object to create entries in a foreign currency, **same format as invoices/bills**: `{ "sourceCurrency": "USD" }` (auto-fetch platform rate) or `{ "sourceCurrency": "USD", "exchangeRate": 0.74 }` (custom rate). No org or platform rate for that date: refused (422); send exchangeRate. The currency must be enabled for the org. Omit the field for base currency journals.

```json
// Base currency journal (omit currency):
{ "saveAsDraft": false, "reference": "JV-001", "valueDate": "2026-02-08", "journalEntries": [...] }

// Foreign currency journal (auto platform rate):
{ "saveAsDraft": false, "reference": "JV-001", "valueDate": "2026-02-08", "currency": { "sourceCurrency": "USD" }, "journalEntries": [...] }

// Foreign currency journal (custom rate):
{ "saveAsDraft": false, "reference": "JV-001", "valueDate": "2026-02-08", "currency": { "sourceCurrency": "USD", "exchangeRate": 0.74 }, "journalEntries": [...] }
```

**Three restrictions apply to foreign currency journals:**
1. **No controlled accounts**: accounts with `controlFlag` (AR, AP) cannot be used. Use invoices/bills for AR/AP entries instead.
2. **No FX accounts**: FX Unrealized Gain/Loss/Rounding accounts are system-managed and cannot be posted to directly.
3. **Bank accounts must match currency**: a USD journal can only post to USD-denominated bank accounts, not SGD bank accounts. All other non-controlled accounts (expenses, revenue, assets, liabilities) are available regardless of journal currency.

### Journal entry field format
**Cause**: Using `debit`/`credit` as separate number fields on journal entries.
**Fix**: Each entry uses `amount` (number) + `type` (`"DEBIT"` or `"CREDIT"`, UPPERCASE strings).
```json
// WRONG:
{ "accountResourceId": "uuid", "debit": 500, "credit": 0 }

// CORRECT:
{ "accountResourceId": "uuid", "amount": 500, "type": "DEBIT" }
```

---

## Cash Entry Errors

### saveAsDraft: true on a cash endpoint (422)
```
Cash entries are always recorded as active and cannot be saved as a draft
Cash transfers are always recorded as active and cannot be saved as a draft
```
**Cause**: Sending `saveAsDraft: true` to `POST /cash-in-entries`, `POST /cash-out-entries` or `POST /cash-transfers`. The accounting service records every direct cash journal ACTIVE, so the flag cannot be honoured; the API refuses it rather than dropping it and handing back a posted entry.
**Fix**: Send `false`, or omit it (the endpoint defaults to `false`). There is no draft to finalize later.
```json
{ "saveAsDraft": false, "reference": "CI-001", "valueDate": "2026-02-08",
  "accountResourceId": "uuid-bank", "lines": [...] }
```
The same applies on update: `PUT /cash-in-entries/:id` with `saveAsDraft: true` returns 422 `Journal is not draft`, because the stored entry never is one.

### Wrong structure: flat fields vs lines
**Cause**: Using flat structure with `amount`, `bankAccountResourceId`, `description` fields.
**Fix**: Cash entries use `accountResourceId` at top level (the BANK account) + `lines` array for offset entries (`journalEntries` accepted as alias).
```json
// WRONG:
{ "saveAsDraft": false, "reference": "CI-001", "valueDate": "2026-02-08",
  "amount": 500, "bankAccountResourceId": "uuid", "accountResourceId": "uuid", "description": "Deposit" }

// CORRECT:
{ "saveAsDraft": false, "reference": "CI-001", "valueDate": "2026-02-08",
  "accountResourceId": "uuid-of-bank-account",
  "lines": [{ "accountResourceId": "uuid-of-revenue-account", "amount": 500, "type": "CREDIT" }] }
```

---

## Credit Application Errors

### Wrong structure: flat vs credits array
**Cause**: Sending a flat object `{ creditNoteResourceId, amount }` instead of wrapped in `credits` array.
**Fix**: Wrap in `credits` array and use `amountApplied` (NOT `amount`).
```json
// WRONG:
{ "creditNoteResourceId": "uuid", "amount": 225.00 }

// CORRECT:
{ "credits": [{ "creditNoteResourceId": "uuid", "amountApplied": 225.00 }] }
```

---

## Invoice GET Response Quirks

### Line item account field asymmetry
**Symptom**: Code expecting `accountResourceId` on line items from GET response fails.
**Cause**: GET responses use `organizationAccountResourceId` for line item accounts, but POST uses `accountResourceId`.
**Fix**: When reading invoice data back, use `organizationAccountResourceId` to access the account. When creating, use `accountResourceId`.

---

## Withholding Tax Errors

### WITHHOLDING_CODE_NOT_FOUND (422)

**Request**: POST /api/v1/bills with `withholdingTax` on line items
**Error**: `"WITHHOLDING_CODE_NOT_FOUND"` or similar withholding-related error
**Cause**: The organization does not have withholding tax enabled, or the code is invalid for this region.
**Fix**: First check the code against `list_withholding_codes` (`GET /withholding-codes`): codes contain a space (`WC 158`, not `WC158`). If the organization does not use withholding (Singapore orgs typically don't; Philippines orgs do), remove `withholdingTax` from the line items, retry, and tell the user the bill was recorded without it. Never strip it silently: the withholding disappears from the bill.

---

## Pagination Errors

### `page`/`size` silently ignored (GOTCHA)
**Cause**: Sending `?page=0&size=100` or `?page=1&size=50` to any GET list endpoint.
**Behavior**: These params are silently ignored; API returns default results (limit=100, offset=0). No error is returned, making this bug hard to detect.
**Fix**: Use `?limit=100&offset=0` instead. Never use `page` or `size`.

### "limit must be 1 or greater" (422)
**Cause**: Sending `?limit=0` on a GET endpoint.
**Fix**: Minimum limit is 1.

### "limit must be 1000 or less" (422)
**Cause**: Sending `?limit=1001` or higher on a GET endpoint.
**Fix**: Maximum limit is 1000. To fetch all records, paginate with `limit=1000&offset=0`, then `limit=1000&offset=1` (offset is a page number, not row-skip), etc. On the row-offset endpoints the second page is `offset=1000` instead. Exceptions, where `offset` is a 0-indexed ROW offset (next page = offset + limit): `POST /generate-reports/general-ledger` and `templated-general-ledger`, the AR/AP details reports (`ar-details-report`, `ap-details-report`, `templated-ar-details-report`, `templated-ap-details-report`), `/purchase-items` (list and search), `GET /organization/currencies/{code}/rates`, and `POST /employees/payouts/search`.

### "offset must be 65536 or less" (422)
**Cause**: Offset exceeds maximum.
**Fix**: Maximum offset is 65536. For datasets larger than ~65K records, use POST /search with filters to narrow results.

---

## Search Errors

### "sort is required if [offset] is present" (422)
**Cause**: Using `offset` in search without providing `sort`.
**Fix**: When paginating with `offset`, MUST include `sort` as an object:
```json
// WRONG (missing sort or using top-level sortBy):
{ "limit": 10, "offset": 0, "sortBy": ["valueDate"], "order": "DESC" }

// CORRECT (sort is an object with sortBy array):
{ "limit": 10, "offset": 0, "sort": { "sortBy": ["valueDate"], "order": "DESC" } }
```

### "Invalid request body" (400): wrong sort format
**Cause**: `sort` is a string instead of an object, or `sortBy` is a string instead of array.
**Fix**: `sort` must be `{ sortBy: ["field1"], order: "ASC"|"DESC" }`. `sortBy` must be an array.

---

## General / Transient Errors

### 500 Internal Server Error (intermittent)
**Cause**: Server-side transient issue.
**Fix**: Retry a read once. A create or change may have saved: never repeat it blindly, look the record up first.

### `idempotency_*` (409, 422, 503)
Answers to a request sent with an `Idempotency-Key`. Over REST the key makes repeating a create safe. What to do with each: jaz-api-reference `endpoints.md` → Safe Retries.

### 429 Too Many Requests (rare)
**Cause**: Too many concurrent requests.
**Fix**: Limit to 5 concurrent requests. Use exponential backoff: 1s, 2s, 4s.

### `plan_upgrade_required` (402)
**Cause**: The organization's plan does not include the endpoint or module. On Free, every call.
**Fix**: Do not retry. The organization subscribes or upgrades at `https://app.jaz.ai/home?modal=subscription`.

### `USAGE_CAP_REACHED` (402): 30-day limit on new records
**Cause**: A create past the organization's limit on new records of one type (invoices, bills, journals and so on) over a rolling 30 days. The message names the type and the day room next frees up, day first (`02/01/27` is 2 Jan 2027), or "tomorrow". More room comes back day by day after that. `error_details`: `error_args` is [record type, used, refusal point, resetsAt (ISO)] as strings, `resets_on` the org-local day (`yyyy-mm-dd`). A batch refused before it was saved also carries `needed` and `room`: how many records it needs and how many still fit. The refusal point includes a margin, so it is not the plan's stated limit. Retry-After is the wait in seconds (at least 60).
**Fix**: Not a plan restriction: upgrading does not lift it. For a batch, send at most `room` records now; otherwise try again on that day. Only Jaz raises the limit (support@jaz.ai).

### "resourceId must be a valid version 4 UUID" (422)
**Cause**: Passing a non-UUID string where a resource ID is expected.
**Fix**: Ensure all resource IDs are valid UUIDs (format: `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`).

---

## Tax Profiles

### "Tax profile name already exists" (422): duplicate name
**Cause**: Creating a tax profile with a name that already exists in the org.
**Fix**: Search first with `POST /tax-profiles/search` using `filter.name.eq`. Agent tools auto-guard.

### Tax profile wrong scope: `appliesToSale`/`appliesToPurchase` mismatch
**Cause**: Using a sales-only tax profile on a bill (purchase), or vice versa.
**Fix**: Use `POST /tax-profiles/search` with `filter.appliesToPurchase.eq: true` for bills, `filter.appliesToSale.eq: true` for invoices.

---

## Cash Entries

### "accountEntryResourceId is a required field" (422): legacy validation
**Cause**: Older API versions require `accountEntryResourceId` on cash entry PUT. Now auto-populated server-side if omitted.
**Fix**: If encountered, the value is the cashflow-transaction `resourceId` from LIST (NOT the `parentEntityResourceId` from CREATE).

### Internal Server Error (500) on cash entry PUT: missing `accountResourceId`
**Cause**: `accountResourceId` (bank account) omitted from PUT body. Unlike `accountEntryResourceId` (auto-populated), `accountResourceId` is **required**; omitting causes 500.
**Fix**: Always include `accountResourceId` in PUT body. Get it from the original create response or bank accounts list.

---

## Contacts

### "Invalid request body" (400) on contact PUT: `emails` vs `email`
**Cause**: Sending `emails` (array from GET response) in PUT body. PUT accepts `email` (string), not `emails` (array).
**Fix**: Use `email: "user@example.com"` (string) in PUT body, not `emails: [{email, label}]` (array from GET).

---

## Journals

### "Unbalanced journal" (422): debit/credit mismatch
**Cause**: Sum of DEBIT amounts ≠ sum of CREDIT amounts in journal entries.
**Fix**: Verify math before POSTing. Agent tools pre-flight check catches this.

---

## Invoices / Bills

### "Sale Reference already exists" (422): duplicate reference
**Cause**: Creating an invoice, customer credit note, quote or order with a `reference` that already exists in the org.
**Fix**: Do not invent a number. For anything the organization issues, set `autoReference: true` (or call `get_next_reference` first) to take the next number from its own series. Bills, supplier credit notes and manual journals never return this error: they accept a duplicate reference silently and book a second document, so search by reference before re-creating one after an uncertain result. For a bill or supplier credit note use the supplier's own document number.

---

### Quick Fix Errors

**207 Multi-Status**: Not an error. The API returns 207 when one or more items in the batch failed. Response body is the same shape as 200: `{ updated: [...], failed: [{ resourceId, error, errorCode }] }`. Always check `failed.length`: on partial failure, some items succeeded (`updated`) while others failed (`failed`). Retry pattern: only retry the `failed` resourceIds, not the whole batch.

**"INACTIVE_OR_DELETED_ACCOUNT"**: The account referenced in the update is deleted or inactive. Verify the account UUID is valid and active.

**"Cannot update ACTIVE entry"**: a per-record quick-fix failure. Do NOT void and recreate; edit the record with its own update tool: `update_invoice` / `update_bill` / `update_cash_in` / `update_cash_out` / `update_journal`.

**"TRANSACTION_LOCKED"**: Transaction is in a locked period. Cannot update.

**"Item name is required to bulk update purchase item details"**: Line-item quick-fix for purchase entities requires `name` in attributes.

---

### Nano-Classifier Errors

**"classes must be an array"** or **400 Invalid request body**: Sending `classNames` or `[{className: "..."}]` instead of `classes: ["..."]`. CREATE expects `classes` as a flat `string[]`.

**`printable` field missing**: `printable: boolean` is required on CREATE. Omitting it defaults to `false` on the API side, but explicitly sending `false` or `true` is recommended.

**GET returns `undefined` / empty**: GET single nano-classifier is double-wrapped: `{data: {data: [...], totalElements, totalPages}}`. If you read `res.data` directly expecting a single classifier, you get the inner paginated object. Extract `res.data.data[0]`.

---

### Payment Record Errors

**404 on payment GET**: Using a cashflow transaction ID (`POST /cashflow-transactions/search` returns these) instead of a payment ID. Payment resourceIds come from the parent document: `GET /invoices/:id` → `paymentRecords[].resourceId`.

**Cashflow transaction ID ≠ payment ID**: These are different entities. Cashflow transactions are a ledger view; payment records are the actual payment objects attached to invoices/bills.

#### Payment adjustment errors (422)

The `adjustment` object on a payment is validated server-side. The API returns the code as `error_type` with a human message. Do NOT pre-validate any of these; surface the 422.

Two of the seven never reach you through this path: a zero `adjustmentValue` and a missing `adjustmentAccountResourceId` are caught by the API layer's own field validation first and come back as a `validation_error`, not as the code below. `INVALID_PAYMENT_ADJUSTMENT_AMOUNT` still reaches you via the decimal-scale rule.

| `error_type` | Cause | Fix |
|---|---|---|
| `INVALID_PAYMENT_ADJUSTMENT_AMOUNT` | `adjustmentValue` is zero, or has more than 2 decimal places | Send a non-zero value rounded to 2dp. Zero is the absence of an adjustment, not an adjustment of nothing; omit the object instead |
| `PAYMENT_ADJUSTMENT_ACCOUNT_REQUIRED` | No `adjustmentAccountResourceId` | Supply one |
| `INVALID_PAYMENT_ADJUSTMENT_ACCOUNT` | Account is a control account (AR, AP, the VAT pair, the FX accounts, Retained Earnings, withholding tax), a bank or cash account, deposit-linked, missing, or deleted | Pick an ordinary postable account. Most seeded accounts qualify: Rounding, Other Income, Bank Charges |
| `PAYMENT_ADJUSTMENT_MAKES_NET_CASH_INVALID` | Net cash would not remain above zero | Reduce the magnitude of a negative adjustment |
| `PAYMENT_ADJUSTMENT_NOT_APPLICABLE_FOR_PAYMENT_METHOD` | Method is `DEBT_WRITE_OFF`, `CLEARING_SETTLEMENT`, `INTER_COMPANY` or `WITHHOLDING_TAX_CERTIFICATE` | Those record a settlement, not a bank movement, so there is no cash leg to adjust. Drop the adjustment |
| `PAYMENT_ADJUSTMENT_CANNOT_CHANGE_WHEN_RECONCILED` | The payment is matched to a bank statement entry and the request would change its adjustment | **Reachable.** The update path reads the caller's adjustment, and since August 2026 the comparison covers amount, account AND description, so an account-only or description-only move trips it too. Un-reconcile the payment first, or resend the adjustment unchanged. Resending all three values unchanged, or omitting the field, is not a change. See rule 160 |
| `DELETE_TRANSACTION_VALUE_DATE_CANNOT_BE_EARLIER_THAN_LOCK_DATE` | An account on the payment's ledger rows has a lock date later than the payment `valueDate` | An update deletes and recreates the ledger rows, so the delete half trips first and the code names a delete for a call that was an update. Since August 2026 the adjustment account is in scope too. Not adjustment-specific: changing the `reference`, `valueDate`, `paymentMethod`, either amount or the bank account is lock-date validated on its own. Clear the lock via `update_account`, or leave the ledger rows alone. Verified on production 2026-08-11 |
| `PAYMENT_ADJUSTMENT_NOT_APPLICABLE_FOR_BATCH_PAYMENT` | Batch payments do not support adjustments | Record the adjustment on an individual payment |

---

### Sub-Resource Response Errors

**`Cannot read property 'data'` / TypeError**: `GET /invoices/:id/credits` and `GET /bills/:id/credits` return a BARE `[]` when no credits are applied (else `{TotalElements, data}`), so `.data` on the empty case fails. Accept both shapes. The `/payments` sub-resources always answer `{data: [...]}`.

---

## Claims Errors

### "CLAIM_REFERENCE_REQUIRED_AT_SUBMIT" (422)
**Cause**: A claim was submitted without a `reference` (via `create_claim`/`update_claim` with `saveAsDraft: false`, `submit_claim`, or `bulk_submit_claims`). A DRAFT can be saved without one, but submitting requires it.
**Fix**: Set `reference` (e.g. `update_claim`), then submit. Don't pre-validate; surface the 422.

### "CLAIM_NOT_SUBMITTABLE" (422)
**Cause**: A lifecycle transition was attempted from an illegal status, e.g. submitting a non-DRAFT claim ("Only DRAFT claims can be submitted (current status: PROCESSED)"). Match on the code, never the message text: the messages name the current status.
**Fix**: Check the current status (`get_claim`) and use the legal transition. Don't pre-check; surface the error.

### "CLAIM_NOT_EDITABLE" (422)
**Cause**: `update_claim` on a FINALIZED, REJECTED or CANCELLED claim ("Claim with status FINALIZED can't be edited"). DRAFT, FOR_APPROVAL and PROCESSED (un-posted too) are editable, by role: the claim's own employee edits only a DRAFT, a claims Manager or Admin any of the three. A caller without the role is refused as unauthorized, not with this code.
**Fix**: Read its status (`get_claim`). FINALIZED: `unpost_claim` takes it back to PROCESSED, which a claims Manager or Admin can edit, then convert it again (`preview_claims_conversion`, then `convert_claims_to_journal`). REJECTED or CANCELLED: it cannot be edited.

### "CLAIM_FIELD_LOCKED_AFTER_APPROVAL" (422)
**Cause**: An edit of a PROCESSED claim (approved, or un-posted) changes its claim profile, approver, currency or exchange rate ("Currency can't be changed once a claim is approved"). The same value sent back is not a change.
**Fix**: Leave those fields out and send the edit again: nothing of the refused edit was saved. A submitted claim's employee is locked the same way (`CLAIM_EMPLOYEE_LOCKED_AFTER_SUBMIT`).

### "CLAIM_SUBMIT_TAX_REQUIRED_INCLUSIVE" (422)
**Cause**: A claim was submitted under a claim profile whose `taxMode` is `INCLUSIVE`, but a line carries no tax ("The claim profile is INCLUSIVE — the claim must be tax-inclusive and every line item must carry a tax profile"). Lines inherit tax from their **claim type's** `taxProfileResourceId`; a claim type created without one yields tax-less lines that can't submit under an INCLUSIVE profile. (A `NO_TAX` profile has no such requirement.)
**Fix**: Give the claim type a `taxProfileResourceId` (e.g. a Standard-Rated Purchases profile; find one via `search_tax_profiles`) so its lines inherit tax, or set tax on the line, then resubmit. The draft saves fine without tax; this only fires at submit.

### "CLAIM_COMMIT_PAYOUT_DATE_BEFORE_JOURNAL_DATE" (422)
**Cause**: `convert_claims_to_journal` recorded a payout with a `payoutValueDate` earlier than its `valueDate` ("The payout date (...) cannot be before the journal date ..."). Refused before anything is posted.
**Fix**: Send a `payoutValueDate` on or after `valueDate`, or leave it out to date the payouts on the journal date.

### "CLAIM_COMMIT_PAYOUT_REFERENCE_TOO_LONG" (422)
**Cause**: `payoutReference` is over 255 characters. Refused before anything is posted.
**Fix**: Shorten it, or leave it out for a generated reference.

### "CLAIM_TYPE_EXPENSE_ACCOUNT_REQUIRED" (422)
**Cause**: `create_claim_type` was called without `expenseAccountResourceId` ("ClaimType expenseAccountResourceId is required"). The field reads as optional in the schema but the server requires it on create.
**Fix**: Find an expense GL account via `search_accounts`; `accountType` is a **display label** (`"Operating Expense"`, `"Direct Costs"`), NOT an enum like `"EXPENSE"` (which returns zero rows); then pass its `resourceId` as `expenseAccountResourceId`.

### "EMPLOYEE_USER_NOT_FOUND" (422)
**Cause**: `add_employee` / `update_employee` / `bind_employee_user` was given a `userResourceId` that isn't a user ("User not found for userResourceId …"). The usual mistake: passing an org-user record's own `resourceId` instead of its `userResourceId`.
**Fix**: Use `search_org_users` and read the member's **`userResourceId`** field (not the org-user record's `resourceId`), then retry. Each user links to at most one employee per org. To move a link, relink with `update_employee` `userResourceId` or unlink with `clearFields: ["userResourceId"]`.

### "EMPLOYEE_CLAIM_PROFILE_REQUIRED" (422)
**Cause**: An employee with Eligible for Claims on has no claim profile ("An employee eligible for claims needs a claim profile"): `add_employee` with a profile left out and `isEligibleClaims` true, or `update_employee` turning Claims on or removing the profile while it is on. The org default is NOT auto-applied for employees (unlike claims). A profile is needed only while Claims is on.
**Fix**: Pick a profile via `search_claim_profiles` and pass its `resourceId` as `claimProfileResourceId`. For a payroll-only employee, leave Claims off and send `isEligiblePayruns: true` instead. The profile is locked while the employee has unsettled claims.

### "EMPLOYEE_ELIGIBILITY_REQUIRED" (422)
**Cause**: The save would leave both Eligible for Claims and Eligible for Payruns off ("Turn on Eligible for Claims, Eligible for Payruns or both"). `add_employee` with no profile and no `isEligiblePayruns` lands here.
**Fix**: Set `isEligiblePayruns: true`, or give a claim profile for Claims.

### "EMPLOYEE_PAYRUNS_ELIGIBILITY_LOCKED" (422)
**Cause**: `update_employee` turned Eligible for Payruns off while the employee is in a draft or approved (PROCESSED) payrun; the message names the runs.
**Fix**: Remove the employee from a draft run (`remove_payrun_employees`), then retry; an approved run is locked: if that payroll is not going ahead, the person voids it in the web app (the agent never voids a payrun) and the others are paid in a new run; never finalize a run only to free the employee, since finalizing posts its journal. Relay the message as is.

### "EMPLOYEE_CLAIMS_ELIGIBILITY_LOCKED" (422)
**Cause**: `update_employee` turned Eligible for Claims off while a claim awaits approval or posting, or a claims balance is left (owed, or an advance not yet claimed). The message names everything open ("The employee is still owed SGD 45.00 in claims. Record a payout for the balance before turning off Eligible for Claims.").
**Fix**: Settle what the message names (approve or reject the claim, record the payout), then retry. Relay the message as is.

### "EMPLOYEE_SETTLEMENT_CHECK_UNAVAILABLE" (422)
**Cause**: The claim balance could not be verified right now ("Could not verify this employee's claim balance right now, please try again"). Nothing changed.
**Fix**: Retry the same `update_employee` later.

### "CLAIM_EMPLOYEE_NOT_ELIGIBLE" (422)
**Cause**: A claim or advance was created, moved, submitted or paid out for an employee who is not eligible for claims ("Jane Lim is not eligible for claims").
**Fix**: Pick the employee with `search_employees` `isEligibleClaims` true, or turn Eligible for Claims on with `update_employee` (ask the user first).

### "PAYRUN_EMPLOYEE_NOT_ELIGIBLE" (422)
**Cause**: `add_payrun_employees` named an employee who is not eligible for payruns ("Raj Kumar is not eligible for payruns"). Fill and create-with-populate skip such employees silently.
**Fix**: Pick the employee with `search_employees` `isEligiblePayruns` true, or turn Eligible for Payruns on with `update_employee` (ask the user first).

### "PAYRUN_NOT_PROCESSED" (422, or a `validate_payrun` error)
**Cause**: The step takes an approved (PROCESSED) run: `finalize_payrun` on a DRAFT, FOR_APPROVAL, REJECTED, CANCELLED or VOID run, `void_payrun` on a FINALIZED one (unpost it first; a VOID run comes back unchanged). `validate_payrun` and `preview_payrun_journal` on such a run list it first, then every other problem (on a DRAFT: missing fields, no payslips, payslips with no lines).
**Fix**: Read the run's status (`get_payrun`). DRAFT: fix what the check lists, then approve it (`approve_payrun`, after a yes). FOR_APPROVAL: a manager approves it first; it is locked while it waits, so a fix means a manager sends it back first (`request_payrun_changes`). FINALIZED, to void: unpost it first (`unpost_payrun`). VOID, REJECTED or CANCELLED: it has ended and cannot be checked or approved; create a new run if one is still needed.

### "PAYRUN_NOT_DRAFT" / "PAYRUN_NOT_VOID" (422)
**Cause**: `PAYRUN_NOT_DRAFT`: a change only a DRAFT takes (a header field, payslips) sent to any other run; an approve sent to a run that is not DRAFT, FOR_APPROVAL or PROCESSED; a delete sent to a FOR_APPROVAL, PROCESSED or FINALIZED run. A PROCESSED or FINALIZED run takes only its payslip template and attachments; a REJECTED or CANCELLED run nothing. `PAYRUN_NOT_VOID`: `voidReason` sent to a run that is not VOID.
**Fix**: Read the run's status (`get_payrun`). An edit of a FOR_APPROVAL run: a manager sends it back first (`request_payrun_changes`). An approve: a FINALIZED run is already approved and posted (nothing to do); a VOID, REJECTED or CANCELLED run cannot be approved (a new run if one is still needed). A delete: cancel a FOR_APPROVAL run first (`cancel_payrun`); void a PROCESSED one (a FINALIZED run is unposted, then voided). Anything else on a posted run: unpost, void, then a new run. Leave `voidReason` out unless the run is VOID.

### "PAYRUN_NOT_SUBMITTABLE" / "PAYRUN_CHANGES_NOT_REQUESTABLE" / "PAYRUN_NOT_REJECTABLE" / "PAYRUN_NOT_CANCELLABLE" (422)
**Cause**: The approval step does not fit the run's status. Only a DRAFT is submitted (`submit_payrun`); only a run waiting for approval (FOR_APPROVAL) is sent back (`request_payrun_changes`) or rejected (`reject_payrun`); only a DRAFT or FOR_APPROVAL run is cancelled (`cancel_payrun`). A run already sent back is a DRAFT with `changesRequested` true, so sending it back again is refused.
**Fix**: Read the run's status (`get_payrun`). Already sent back: nothing to do. A DRAFT never submitted: its preparer can still edit it; to end it, cancel it. PROCESSED: void it to end it; FINALIZED: unpost, then void. REJECTED, CANCELLED or VOID: it has ended; create a new run if one is still needed.

### "PAYRUN_CHANGE_REQUEST_MESSAGE_REQUIRED" / "PAYRUN_CANCELLATION_REASON_REQUIRED" / "..._TOO_LONG" (422)
**Cause**: Sending a run back needs a `message` and cancelling one needs a `cancellationReason`, each up to 1,000 characters; a `rejectionReason` is optional, up to 1,000 (`PAYRUN_CHANGE_REQUEST_MESSAGE_TOO_LONG`, `PAYRUN_CANCELLATION_REASON_TOO_LONG`, `PAYRUN_REJECTION_REASON_TOO_LONG`). Clio refuses a blank one before sending.
**Fix**: Send the person's own words; when they gave none, ask once and never make one up. Too long: shorten it, keeping what they said.

### "PAYRUN_APPROVER_ROLE_REQUIRED" (422)
**Cause**: A create or update of a payrun with `saveAsDraft: false` (approve in the same call) by a caller who cannot approve payruns, such as a Payruns Preparer. Clio never sends it: it refuses `saveAsDraft: false` before sending, and `approve_payrun` by a Preparer is refused with NOT_HAVE_ENOUGH_PERMISSION (below).
**Fix**: Save the draft, then approve it with `approve_payrun` (a Payruns Manager or Employees Manager), or submit it for approval (`submit_payrun`).

### "PAYRUN_NOT_FOUND" (422)
**Cause**: No payrun with that id is visible to the signed-in user or the API key in use: it was deleted, or it is another person's run, which a Payruns Preparer cannot see.
**Fix**: List the runs they can see (`search_payruns`). Never read it as proof the run does not exist for everyone.

### "PAYRUN_VOID_NEVER_POSTED" (422)
**Cause**: `void_payrun` on a DRAFT.
**Fix**: Delete it instead (`delete_payrun`).

### "PAYRUN_FREQUENCY_CANNOT_CHANGE" (422)
**Cause**: `update_payrun` sent `payFrequency` to a run that already has one: it is set once.
**Fix**: Create a new run with the other frequency.

### "PAYRUN_POSTING_RULE_MISSING" (422)
**Cause**: `finalize_payrun` with no `payrunPostingRuleResourceId` in an organization with no payrun posting rule (its first rule is always the default, which cannot be unset or deleted).
**Fix**: Create one with the person (`create_payrun_posting_rule`), then finalize again.

### "PAYRUN_NAME_REQUIRED" / "PAYRUN_FREQUENCY_REQUIRED" / "PAYRUN_DATE_REQUIRED" (422)
**Cause**: `approve_payrun` (or filling, for the frequency) on a run missing its name, pay frequency, period dates or payment date. A run is created with only `currencyCode`; approving also needs a `reference`.
**Fix**: Set the field with `update_payrun`, then approve again.

### "PAYRUN_IDEMPOTENCY_KEY_IN_USE" (422)
**Cause**: The `idempotencyKey` was used by a create that asked for a different run.
**Fix**: For the run that key made, send that create again unchanged with the key: it returns that run. For a new run, send a new key or leave it out (one is made).

### "EMPLOYEE_IMPORT_ELIGIBILITY_REQUIRED" / "EMPLOYEE_IMPORT_ELIGIBILITY_INVALID" (preprocess row error)
**Cause**: A `preprocess_employees_file` row has no Eligible For value ("Choose Claims, Payruns or Both in Eligible For") or an unknown one ("Use Claims, Payruns or Both, or leave it blank"). Blank is allowed on an existing employee only.
**Fix**: Set the Eligible For column to Claims, Payruns or Both. If the file has no such column, download the template again. A JSON create row that ends with both flags off is refused whole with `EMPLOYEE_IMPORT_VALIDATION_FAILED`.

### "EMPLOYEE_IMPORT_VALIDATION_FAILED" pay lines (422)
**Cause**: One line per refused row, `row <n> [Pay Profile|Pay From]: <message>`, and nothing is saved: a new Payruns row (or one turning Payruns on for an employee with no pay) without pay; only one of `payProfileResourceId` / `payFromDate`; an unknown or `INACTIVE` profile; an employee who already has pay given another profile ("already has pay set up; change the profile with New Pay on the Pay tab"); a moved first day at or before the previous pay's, or after an ended pay's last day; pay on an archived employee.
**Fix**: A new Payruns row, or one turning Payruns on for an employee with no pay, needs both fields (profile from `search_pay_profiles`, ACTIVE; day as `YYYY-MM-DD`). Any other row gives both or leaves both out, never one alone. Another profile for an employee with pay goes through `create_employee_pay_detail`, not the import. Clio refuses only a `payFromDate` that is not a real `YYYY-MM-DD` day before sending; the platform names every other refused row. After the job, `<name> was saved, but their pay wasn't (<reason>)` fails that row only: set the pay on their Pay tab or with `create_employee_pay_detail`.

### "NOT_HAVE_ENOUGH_PERMISSION" on a payrun (403)
**Cause**: The payruns role of the signed-in user or the API key in use does not allow the step: no payruns role, or a Payruns Preparer, who creates, edits, submits and cancels only their own runs and cannot approve, send back, reject, finalize, unpost, void or record or void payouts.
**Fix**: An approve by a Payruns Preparer: submit the run for approval instead (`submit_payrun`); with no payruns role, neither is possible. Another manager step: a Payruns Manager or Employees Manager does it. An organization admin can change the role; retrying as the same user or key fails again.

### "ACCOUNTING_NO_PERMISSION_PREPARER_ERROR" / "ACCOUNTING_NO_PERMISSION_ADMIN_ERROR" on a payrun (403)
**Cause**: Posting steps also need an Accounting role for the signed-in user, checked after the payruns role. Finalize, bulk finalize, unpost, void and voiding a payout need Accounting Preparer or Admin (`ACCOUNTING_NO_PERMISSION_PREPARER_ERROR`); recording a payout needs Accounting Admin (`ACCOUNTING_NO_PERMISSION_ADMIN_ERROR`).
**Fix**: Name the role the code names; an organization admin grants it. Retrying as the same user fails again.

### "NOT_HAVE_ENOUGH_PERMISSION" on an employee write (403)
**Cause**: Employee writes (create, update, delete, bind user, import, preview import) need the Employees Admin role in the Employees module, for the signed-in user or the API key in use; a Claims Manager is refused. Get and search are unchanged.
**Fix**: An organization admin grants the Employees Admin role (or a key that has it is used). Retrying as the same user or key fails again.

### "DUPLICATE_REPORT_TEMPLATE_EXISTS" (422)
**Cause**: A report template of the same report type already has this name. Names are unique per report type, ignoring case and treating space and `_` alike ("My P&L" and "my_p&l" collide); the same name on another report type is fine.
**Fix**: Pick another name, or update the existing template. The Clio tools refuse this before sending and name the existing template's resourceId.

### "NO_TEMPLATE_FOUND" (422)
**Cause**: A P&L or cashflow default layout was asked for (default configuration, or a create with no `templateConfiguration`) under a framework that has none. Only `IAS_1` and `IFRS_18` have one; `GAAP`, `IND_AS` and `IFRS_SME` pass validation and then land here.
**Fix**: Use `IAS_1` or `IFRS_18`, or pass `templateConfiguration` (for example an existing template's layout, from `get_organization_report_template`).

### "CANNOT_DELETE_REPORT_TEMPLATE" (422)
**Cause**: The template is the default of its report type, or the only template of it.
**Fix**: Make another template the default first (`set_default_organization_report_template`; CLI `clio report-templates set-default`), then delete.

### "TEMPLATE_NOT_FOUND" / "DUPLICATE_TEMPLATE_ORDER" (422)
**Cause**: A report pack's `packTemplates` lists a template that does not exist, or two reports at the same `templateOrder`.
**Fix**: List the templates and send `packTemplates` again. The Clio tools take pack reports as names or ids in order and number them, so neither arises through them.

### "template_not_found" (404, templated reports)
**Cause**: A `generate-reports/templated-*` call named a template that exists but is of another report type. The message ("not found in organization") says the template does not exist; it does.
**Fix**: Pass a template of that report's type.

### Export returns HTTP 200 with an EMPTY body
**Cause**: A `data-exports/{type}` call named a report template it cannot use: one that does not exist, or one of another report type (also an unknown `templateName`). Measured on all 12 template-taking exports. No status code says so.
**Fix**: Pass a template of that export's report type (table in `references/report-templates.md`). `download_export` / `clio exports download` take `template` (a name or id) and check it first; given a raw `templateResourceId`, they report the empty answer as an error instead of retrying it.

---

## Repair Suggestions

When a Jaz tool call fails, the MCP `execute_tool` response may carry a structured `repair` block alongside the existing `error` / `hint` fields.

### Shape

```json
{
  "error": "lineItems[0].accountResourceId is required if [saveAsDraft] is false",
  "status": 422,
  "endpoint": "/api/v1/invoices",
  "hint": "Validation error: check field values against the tool description.",
  "repair": {
    "tool": "search_accounts",
    "arguments": {},
    "reason": "Line item missing accountResourceId. Search for the right GL account first (e.g. by name or accountType), then retry with the resourceId on each line item."
  }
}
```

The `repair` field is OMITTED entirely when no high-confidence pattern matches. The agent then falls back to the free-text `hint` field (existing behavior).

### Safety invariants

- `repair.tool` always starts with a read-only prefix: `search_*`, `list_*`, `get_*`, `view_*`, `describe_*`. Never a write or destructive tool.
- `repair.tool` is verified to exist in the registry before the suggestion ships. Bogus names (typos, naive plurals) are silently dropped.
- Recursion bounded by the existing agent-loop repetition guard (`MAX_REPEAT = 2`): same tool+input retried 3× is blocked.

### Patterns matched in v1

| Trigger | Suggested tool | Used when input contains |
|---|---|---|
| `status === 404` or `not found` | `search_contacts` | `contactResourceId` (string) AND error mentions "contact" |
| `status === 404` on `get_*` / `update_*` / `delete_*` / `finalize_*` / `pay_*` | `search_<entity>s` (only if exists in registry) | any `resourceId` |
| `status === 422` mentioning `accountResourceId` | `search_accounts` | (no input requirement) |
| `status === 422` + `duplicate` / `already exists` on `create_*` | `search_<entity>s` filtered by `reference` | `reference` (string) |
| `status === 422` + tax-profile direction mismatch | `search_tax_profiles` | (no input requirement) |
| `status === 404` on `get_cash_in` / `get_cash_out` | `search_cashflow_transactions` with `type` `JOURNAL_DIRECT_CASH_IN,JOURNAL_DIRECT_CASH_OUT` (no direction filter: a cash-out id sent to `get_cash_in` is in the other direction's rows) | any `resourceId`. Each read takes the `resourceId` or `parentEntityResourceId` of its own direction's row, not the row's `businessTransactionResourceId` or a journal id |
| `status === 404` on `get_journal` | `search_journals` | any `resourceId`. Cash entries are not read as journals: their lines come from `generate_general_ledger` or pseudo-SQL |

Non-API errors (validation, schema, network) do NOT carry a repair suggestion: pattern-matching free-text is too brittle. The existing `hint` field covers those cases.

Every pattern reads the error message with any list of allowed values (`must be one of [...]`) taken out: such a list names every value whatever was wrong, so an export refusal listing `TAX_PROFILE` among its record types does not read as a tax-profile mismatch.

### Recommended agent consumption

```
1. Receive tool error result with `repair` field present.
2. Call execute_tool(repair.tool, repair.arguments).
3. Use the search result to construct a corrected payload.
4. Retry the original tool ONCE with the corrected payload.
5. If it still fails, do NOT loop; surface the error to the user.
```

Repair suggestions are advisory, not authoritative. The agent may ignore them when context (recent tool calls, user intent) suggests a different approach is better.
