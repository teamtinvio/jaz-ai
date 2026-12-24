# Jaz API Field Name Map

> Complete mapping of intuitive/guessed field names to actual Jaz API field names.
> Organized by resource type. Every field verified against production API.

---

## Universal Fields

| What You'd Guess | Actual API Field | Context |
|------------------|-------------------|---------|
| `id` | `resourceId` | Every resource, every response |
| `contactId` | `contactResourceId` | POST body reference |
| `accountId` | `accountResourceId` | POST body reference |
| `bankAccountId` | `accountResourceId` | Payments, cash entries. **Alias `bankAccountResourceId` now accepted on POST.** |
| `taxProfileId` | `taxProfileResourceId` | POST body reference |
| `itemId` | `itemResourceId` | POST body reference |
| `creditNoteId` | `creditNoteResourceId` | POST body reference |

**Pattern**: References always use `<resource>ResourceId` suffix.
**Exception**: Bank account references in payments and cash entries use `accountResourceId` (NOT `bankAccountResourceId`).

---

## Date Fields

| What You'd Guess | Actual API Field | Used In |
|------------------|-------------------|---------|
| `issueDate` | `valueDate` | Invoices, bills, credit notes, journals, cash entries. **Alias `issueDate` now accepted on POST.** |
| `invoiceDate` | `valueDate` | Invoices. **Alias accepted on POST.** |
| `billDate` | `valueDate` | Bills |
| `journalDate` | `valueDate` | Journals |
| `paymentDate` | `valueDate` | Invoice/bill payments (NOT `paymentDate`!) |
| `date` (payment) | `valueDate` | Invoice/bill payments |
| `date` (bank) | `transactionDate` | Bank records |
| `asAtDate` | `endDate` | Reports (trial balance) |

**Pattern**: Transaction documents AND payments use `valueDate`. Bank records use `transactionDate`. Reports use `startDate`/`endDate`.
**CORRECTION**: Payments use `valueDate` (NOT `paymentDate` as previously documented).
**FORMAT**: All dates MUST be `YYYY-MM-DD` strings (e.g., `"2026-02-08"`). ISO datetime and epoch ms are rejected. OAS may declare `integer/int64` but strings work.
**TIMEZONE**: All business dates (`valueDate`, `dueDate`, `startDate`, `endDate`, etc.) are in the **organization's timezone**, both in requests and responses. No timezone conversion is ever needed. Only audit timestamps (`createdAt`, `updatedAt`) are UTC.

### Date Format Matrix (Request vs Response)

| Context | Direction | Format | Example |
|---------|-----------|--------|---------|
| Create/update requests | Inbound | `YYYY-MM-DD` string | `"valueDate": "2026-02-14"` |
| Search filter dates (`DateExpression`) | Inbound | `YYYY-MM-DD` string | `{ "valueDate": { "gte": "2026-01-01" } }` |
| Search filter datetimes (`DateTimeExpression`) | Inbound | RFC3339 string | `{ "createdAt": { "gte": "2026-01-01T00:00:00Z" } }` |
| **ALL response dates** | **Outbound** | **`int64` epoch milliseconds** | `"valueDate": 1707868800000` |

**CRITICAL**: ALL dates in API responses are `int64` epoch milliseconds, including `valueDate`, `createdAt`, `updatedAt`, `approvedAt`, `submittedAt`, `matchDate`, `startDate`, `endDate`, `lastScheduleDate`, `nextScheduleDate`. To convert: `new Date(epochMs).toISOString().slice(0, 10)` → `"2026-02-14"`. Business dates are stored as org-timezone epoch (no conversion needed); only `createdAt`/`updatedAt` are UTC.

**Which fields use DateExpression (YYYY-MM-DD) vs DateTimeExpression (RFC3339)**:
- `DateExpression`: `valueDate`, `dueDate`, `startDate`, `endDate`, `purchaseDate`, `matchDate`, `approvedAt`, `submittedAt`, `depreciationStartDate`, `depreciationEndDate`, `disposalValueDate`, `proratedStartDate`, `lastScheduleDate`, `nextScheduleDate`
- `DateTimeExpression`: `createdAt`, `updatedAt` (on invoices, bills, journals, custom fields)

---

### Middleware Alias Table (Complete)

These aliases are applied by middleware on POST/PUT endpoints. The alias is only used if the canonical field is absent from the request body.

| Alias | Canonical | Middleware | Applied To |
|-------|-----------|------------|-----------|
| `issueDate` | `valueDate` | `txnDateAliases` | POST/PUT: invoices, bills, customer-credit-notes, supplier-credit-notes, journals, cash-in-entries, cash-out-entries, cash-transfers, scheduled/invoices, scheduled/bills, scheduled/journals, scheduled/subscriptions |
| `date` | `valueDate` | `txnDateAliases` | Same as above (all transaction and scheduled create/update endpoints) |
| `paymentDate` | `valueDate` | `paymentAliases` | POST: invoice payments, bill payments. PUT: payments |
| `bankAccountResourceId` | `accountResourceId` | `paymentAliases` | Same as above |
| `paymentAmount` | `refundAmount` | `refundAliases` | POST: customer-credit-notes refunds, supplier-credit-notes refunds |
| `paymentMethod` | `refundMethod` | `refundAliases` | Same as above |
| `name` | `tagName` | `tagAliases` | POST/PUT: tags |
| `name` | `internalName` | `itemAliases` | POST: items, inventory-items |
| `accountType` | `classificationType` | Code-level alias | POST/PUT: chart-of-accounts, bulk-upsert |
| `currencyCode` | `currency` | Code-level alias | POST: chart-of-accounts bulk-upsert |

Aliases apply only to POST/PUT request bodies. Search filter fields use their canonical names (e.g., `tagName` not `name` in `POST /tags/search`).

---

## Organization & Auth

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `apiKey` header | `x-jk-api-key` | API-key route only; OAuth uses Authorization: Bearer |
| `org.id` | `data[0].resourceId` | Org endpoint returns a LIST |
| `org.baseCurrency` | `data[0].currency` | Not `baseCurrency` |
| `org.country` | `data[0].country` | ISO 2-letter code. NOT `countryCode`; that name is a deprecated alias, is optional, and may be absent from the response |

---

## Chart of Accounts

| What You'd Guess | Actual API Field | Context |
|------------------|-------------------|---------|
| `chartOfAccounts` (upsert body) | `accounts` | POST bulk-upsert wrapper |
| `currencyCode` (in POST) | `currency` | POST body (GET returns `currencyCode`!) |
| `accountClass` or `accountType` | `classificationType` | POST body, uses `accountType` values |
| `type` | `accountType` | GET response field |
| `class` | `accountClass` | GET response field |
| `accountNumber` | `code` | String, can be null. **Codes differ between orgs; match by name, not code** |

### classificationType → accountType Mapping

When POSTing, `classificationType` must be one of these exact strings (same as `accountType` from GET):

| classificationType Value | accountClass (GET) |
|-------------------------|-------------------|
| `"Bank Accounts"` | Asset |
| `"Cash"` | Asset |
| `"Current Asset"` | Asset |
| `"Fixed Asset"` | Asset |
| `"Inventory"` | Asset |
| `"Non-current Asset"` | Asset |
| `"Investment"` | Asset |
| `"Goodwill"` | Asset |
| `"Current Liability"` | Liability |
| `"Non-current Liability"` | Liability |
| `"Shareholders Equity"` | Equity |
| `"Operating Revenue"` | Revenue |
| `"Other Revenue"` | Revenue |
| `"Discontinued Income"` | Revenue |
| `"Financing Income"` | Revenue |
| `"Investing Income"` | Revenue |
| `"Operating Expense"` | Expense |
| `"Other Expense"` | Expense |
| `"Direct Costs"` | Expense |
| `"Finance Cost"` | Expense |
| `"Investing Expense"` | Expense |
| `"Income Tax Expense"` | Expense |
| `"Discontinued Expense"` | Expense |

COGS maps to `"Direct Costs"`; "Cost of Goods Sold" is the default account name shipped in the CoA template, not a type.

### Account Create (POST /chart-of-accounts) Fields

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `accountType` | `classificationType` | **Alias `accountType` accepted**, resolved to `classificationType` |
| `currencyCode` | `currency` | POST body uses `currency` (NOT `currencyCode`). **GET response returns `currencyCode`!** Asymmetric. |
| `accountName` | `name` | Account display name, must be unique within org (409 on duplicate) |
| `accountNumber` | `code` | Optional string. System may auto-assign if omitted. |

**Foreign-currency accounts**: Pass `currency: "USD"` (or any enabled currency code) to create a foreign-currency account. Omit `currency` to default to org base currency. Useful for creating foreign-currency bank accounts (e.g., `classificationType: "Bank Accounts"` + `currency: "USD"`).

**Bank account creation shortcut**: `classificationType: "Bank Accounts"` makes the account immediately appear in the bank accounts list and usable for payments, cash entries, and bank record imports. No separate "bank account" endpoint; it's all CoA.

---

## Contacts

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `isCustomer` | `customer` | Plain boolean, NOT `isCustomer` |
| `isSupplier` | `supplier` | Plain boolean, NOT `isSupplier` |
| `contactType: "customer"` | `customer: true` | Boolean, not enum |
| `contactType: "supplier"` | `supplier: true` | Boolean, not enum |
| `defaultCurrencyCode` | `currency` | ISO code string |
| `taxRegistrationNumber` | `taxId` | UEN (SG), TIN (PH). API field is `taxId`. |
| `address.line1` | `addressLine1` | Top-level, NOT nested |
| `address.line2` | `addressLine2` | Top-level |
| `address.city` | `city` | Top-level |
| `address.postalCode` | `postalCode` | Top-level |
| `address.country` | `countryCode` | ISO 2-letter code, top-level |
| `displayName` | `billingName` | Required, set = name |

---

## Items

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `name` | `internalName` | Display name. **Alias `name` now accepted on POST; GET returns both `internalName` and `name`.** |
| `sku` | `itemCode` | Unique code |
| `type` | `type` | `"PRODUCT"` or `"SERVICE"` |
| `sellPrice` | `salePrice` | Decimal |
| `buyPrice` | `purchasePrice` | Decimal |
| `sellAccountId` | `saleAccountResourceId` | CoA UUID |
| `buyAccountId` | `purchaseAccountResourceId` | CoA UUID |
| `sellTaxId` | `saleTaxProfileResourceId` | Tax profile UUID |
| `buyTaxId` | `purchaseTaxProfileResourceId` | Tax profile UUID |
| `sellable` | `appliesToSale` | Boolean |
| `purchasable` | `appliesToPurchase` | Boolean |
| `sellName` | `saleItemName` | REQUIRED when `appliesToSale: true` |
| `buyName` | `purchaseItemName` | REQUIRED when `appliesToPurchase: true` |

---

## Invoices / Bills

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `invoiceNumber` | `reference` | User-visible number |
| `referenceNumber` | `reference` | Same field |
| `issueDate` | `valueDate` | THE invoice date |
| `description` (line item) | `name` | Line item description |
| `price` (line item) | `unitPrice` | Per-unit price |
| `qty` (line item) | `quantity` | Count |
| `taxId` (line item) | `taxProfileResourceId` | Tax profile UUID |
| `accountId` (line item) | `accountResourceId` | CoA UUID (required if !saveAsDraft) |
| `isDraft` | `saveAsDraft` | Boolean, defaults to `false`. Omitting creates a finalized transaction. |
| `currencyCode: "USD"` (string for FX) | SILENTLY IGNORED | Creates invoice in base currency! No error returned |
| `currency: "USD"` (string for FX) | CAUSES 400 ERROR | "Invalid request body"; string form rejected |
| `currency` (object form) | `currency: { sourceCurrency, exchangeRate }` | **ONLY working form** for FX transactions |

---

## Withholding Tax (Bills & Supplier Credit Notes Only)

| What You'd Guess | Actual API Field | Notes |
|---|---|---|
| `tax` | `withholdingTax` | Nested object on each line item |
| `withholdingTaxCode` | `withholdingTax.code` | The ATC, space included (e.g., "WC 158") |
| `withholdingTaxRate` | `withholdingTax.rate` | Numeric percentage (e.g., 1) |
| `withholdingTaxType` | `withholdingTax.type` | corp, ind, final or wvat |
| `withholdingTaxDescription` | `withholdingTax.description` | The code's description |

Copy all four from one `list_withholding_codes` row; a field left out is not stored on the line.

**Line-level only on**: bills and supplier credit notes (EWT). Customer-side withholding (CWT) on invoices is recorded from the customer's BIR Form 2307 with `record_withholding_tax_certificate`, not on invoice lines.

---

## Journals

### Single create (`POST /journals`)

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `lineItems` | `journalEntries` | Array of entries |
| `lines` | `journalEntries` | Same |
| `entries` | `journalEntries` | Same |
| `debit` / `credit` (entry) | `amount` + `type` | `amount`: number, `type`: `"DEBIT"` or `"CREDIT"` (UPPERCASE) |
| `currency: "USD"` (string) | `currency: { sourceCurrency: "USD" }` | **Object form**, same as invoices/bills. Auto-fetches platform rate. Add `exchangeRate: 0.74` for custom rate. No org or platform rate for that date: refused (422); send exchangeRate. Omit for base currency. |

### Bulk upsert (`POST /journals/bulk-upsert`)

DIFFERENT shape from single create, easier to confuse.

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `reference` | `journalReference` | Creates only: a reference already in use posts a second journal, never an update |
| `entries` | `journalEntries` | Array of legs, same name as single create |
| `accountResourceId` (leg) | `organizationAccountResourceId` | **The leg account field is NOT `accountResourceId`.** Single create uses `accountResourceId`; bulk uses `organizationAccountResourceId`. Sending the single-create name is silently dropped and the row fails `INVALID_ACCOUNT_TO_IMPORT_JOURNAL` with `columnValue: null`. |
| `amount` + `type: "DEBIT"` | `debitAmount` / `creditAmount` (separate fields per leg) | Split numeric fields, NOT amount+type. **Send exactly one side and OMIT the other**; do not set the unused side to 0. Both present → `BOTH_CREDIT_AND_DEBIT_ON_A_JOURNAL_ENTRY_LINE_IS_NOT_ALLOWED`; both zero or `<= 0` → rejected too. Neither present → `INVALID_CREDIT_AND_DEBIT_AMOUNT`. |
| `taxInclusion` omitted = tax on top | omitted = **amounts include tax** | Opposite of single create. `false` adds tax on top; legs then balance after tax (100 + 9% against 109). |
| `rowIndex` on the row | `rowIndex` on the **leg** | 1-based, caller-supplied, echoed back in per-row `errorDetails`. It is a leg field for journals, not a row field. |
| `currency: { ... }` (object) | *(no currency field)* | **Journals are the exception to the `currencyCode` rule**: the bulk journal row has no currency field at all and any `currencyCode` sent is discarded. Legs have none either, so this endpoint cannot carry a non-base currency. |

---

## Fixed Assets

### Bulk upsert (`POST /fixed-assets/bulk-upsert`): REQUEST shape

⚠️ **Both dates are EPOCH MILLISECONDS, not `YYYY-MM-DD`.** `purchaseDate` and `depreciationStartDate` are integers on this endpoint (every other bulk-upsert takes `YYYY-MM-DD`). A date string returns a generic 400 "Invalid request body" with no detail. There is no `valueDate`, `cost`, `usefulLifeMonths`, `currencyCode`, `tags` or `resourceId` field here; they are silently discarded.

| Field | Required? | Notes |
|-------|-----------|-------|
| `reference` | required | Natural key |
| `registrationType` | required | `"NEW"` or `"TRANSFER"` |
| `name` | recommended | Asset name |
| `typeCode` | recommended | e.g. `FURNITURE_AND_FIXTURE`, `COMPUTER_AND_ELECTRONIC` |
| `typeName` | recommended | Human label, e.g. `"Furniture and Fixtures"` |
| `category` | recommended | `"TANGIBLE"` or `"INTANGIBLE"` |
| `purchaseAmount` | recommended | Acquisition cost (there is no `cost` alias) |
| `purchaseDate` | recommended | Acquisition date, **epoch milliseconds** |
| `depreciationStartDate` | optional | **Epoch milliseconds.** Omit to default to `purchaseDate` |
| `effectiveLife` | recommended | Months (there is no `usefulLifeMonths` alias) |
| `depreciationMethod` | recommended | `"STRAIGHT_LINE"` or `"NO_DEPRECIATION"` |
| `purchaseAssetAccountResourceId` | recommended | Asset account UUIDv4 |
| `depreciationExpenseAccountResourceId` | recommended | Depreciation expense account UUIDv4 |
| `accumulatedDepreciationAccountResourceId` | recommended | Accum dep account UUIDv4 |
| `purchaseBusinessTransactionType` | required for `NEW` | `"PURCHASE"` \| `"SALE"` \| `"JOURNAL_MANUAL"` \| `"JOURNAL_CASHFLOW"` \| `"JOURNAL_DIRECT_CASH_IN"` \| `"JOURNAL_DIRECT_CASH_OUT"` \| `"JOURNAL_CASH_TRANSFER"` |
| `purchaseBusinessTransactionResourceId` | required for `NEW` | Purchase LINE ITEM resourceId, must be UNLINKED |
| `accumulatedDepreciationAtTransferDate` | `TRANSFER` only | Depreciation already booked in the source system |
| `bookValueAtTransferDate` | `TRANSFER` only | Remaining undepreciated value |

### Single create (`POST /fixed-assets`)

Uses `purchaseAmount` + `purchaseDate` + `effectiveLife` + `purchaseAssetAccountResourceId` + `depreciationExpenseAccountResourceId`. CLI command `clio fixed-assets create` mirrors this. Same field names as bulk-upsert, but dates here are `YYYY-MM-DD` strings; see warning above.

---

## Cash Entries (CREATE request shape)

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `bankAccountResourceId` | `accountResourceId` (top level) | The BANK account UUID, NOT `bankAccountResourceId` |
| `amount` (flat) | `lines[].amount` | Cash entries use `lines` array (canonical). `journalEntries` is accepted as alias. |
| `description` | NOT USED | Cash entries do not have a flat `description` field |
| `bankAccount` | `accountResourceId` (top level) | Same as above |
| offset account | `lines[].accountResourceId` | The offsetting account goes in `lines` |
| (omit saveAsDraft) | `saveAsDraft` | Send `false` or omit. `true` is refused with a 422; cash entries have no draft state |

## Cash Entries (LIST/GET response shape, DIFFERENT from CREATE!)

Cash-in/out/transfer LIST and GET return **cashflow-transaction objects**, NOT journal objects:

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `resourceId` | `resourceId` | **Cashflow-transaction ID**; use for GET by ID. NOT the same as CREATE response! |
| `reference` | `transactionReference` | NOT `reference`, different field name than journals |
| `status` | `transactionStatus` | NOT `status`. Values: `ACTIVE`, `VOID` (not `DRAFT`/`APPROVED`) |
| `valueDate` (string) | `valueDate` (epoch ms) | **Number, NOT string!** Convert: `new Date(epochMs).toISOString().slice(0,10)` |
| `lines` / `journalEntries` | NOT PRESENT | Cash GET responses do NOT include offset entries, only `totalAmount` |
| `amount` | `totalAmount` | The total amount of the cash entry |
| `accountName` | `account.name` | Nested object: `{ name, resourceId, accountType, accountClass }` |
| `bankAccountId` | `organizationAccountResourceId` | Bank account resource ID (flat field) |
| `type` | `businessTransactionType` | `JOURNAL_DIRECT_CASH_IN`, `JOURNAL_DIRECT_CASH_OUT`, `JOURNAL_CASH_TRANSFER` |
| `direction` | `direction` | `PAYIN` or `PAYOUT` |
| (from CREATE) | `parentEntityResourceId` | The CREATE-returned resourceId appears here; use for DELETE |

## Cash Entries (UPDATE/PUT request shape)

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `bankAccount` | `accountResourceId` | **Required**: bank account resourceId. Omitting causes 500. |
| (not needed) | `accountEntryResourceId` | Optional: auto-populated by API from existing journal entry. |
| (not needed) | `resourceId` | Required in body; same as URL path param (`parentEntityResourceId` from CREATE). |

PUT URL: `/cash-in-entries/:parentEntityResourceId` (or `/cash-out-entries/:id`)

## Contacts (UPDATE/PUT request shape)

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `emails` (array) | `email` (string) | PUT accepts `email: "user@example.com"` (string). GET returns `emails: [{email, label}]` (array). Sending `emails` array → 400. |
| `isCustomer` | `customer` | Boolean, required on PUT. |
| `isSupplier` | `supplier` | Boolean, required on PUT. |

### ID Mapping (CRITICAL)

```
CREATE → { resourceId: "A" }         ← This is parentEntityResourceId
LIST   → { resourceId: "B",          ← This is the cashflow-transaction ID (GET accepts it)
            businessTransactionResourceId: "C",   ← underlying journal ID (don't use)
            parentEntityResourceId: "A" }          ← matches CREATE response
GET    → accepts "B" (cashflow-transaction ID) or "A" (parentEntityResourceId)
PUT    → expects "A" (parentEntityResourceId); body needs resourceId: "A"
DELETE → expects "A" (parentEntityResourceId, via /cash-entries/:id)
```

---

## Payments

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `amount` | `paymentAmount` | **Bank account currency**: actual cash moved. NOT `amount`. |
| (none) | `transactionAmount` | **Transaction document currency (invoice/bill/credit note)**: amount applied to balance. Equal to `paymentAmount` for same-currency. For FX: differs (e.g., USD invoice paid from SGD bank at 1.35 → `paymentAmount: 1350`, `transactionAmount: 1000`). |
| `bankAccountResourceId` | `accountResourceId` | Canonical is `accountResourceId`. **Alias `bankAccountResourceId` now accepted on POST.** |
| (none) | `paymentMethod` | Default: `"BANK_TRANSFER"`. Full enum: `CASH`, `BANK_TRANSFER`, `CREDIT_CARD`, `CHEQUE`, `E_WALLET`, `WITHHOLDING_TAX_CERTIFICATE`, `CLEARING_SETTLEMENT`, `DEBT_WRITE_OFF`, `INTER_COMPANY`, `OTHER`, `PAYMENT_GATEWAY` |
| (none) | `reference` | Required: payment reference string |
| `date` / `paymentDate` | `valueDate` | NOT `paymentDate`, NOT `date`. Must be `YYYY-MM-DD` |
| (flat object) | `{ payments: [...] }` | Must be wrapped in array |

**Cross-currency payments**: `paymentAmount` is the bank account currency amount (actual cash moved), `transactionAmount` is the invoice/bill currency amount (applied to balance). Verified via live FX testing: USD invoice ($1000) paid from SGD bank at 1.35 rate → `paymentAmount: 1350` (SGD), `transactionAmount: 1000` (USD).
**Bill payments**: Standalone `POST /bills/{id}/payments` was broken (nil pointer dereference), fixed in backend PR #112. Embed-in-creation pattern is still a valid alternative.
**Invoice payments**: Standalone `POST /invoices/{id}/payments` works fine.
**TransactionFeeCollected**: NOT supported on bill payments (model field missing). Only invoice payments support collected fees.

---

## Tags

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `name` | `tagName` | **Alias `name` now accepted on POST; GET returns both `tagName` and `name`.** |
| `tag: "name"` (string) | `tags: ["name"]` (array) | ALL transaction types use `tags: string[]`. CLI wraps single `--tag` to array. |

**Supported on**: invoices, bills, customer credit notes, supplier credit notes, journals, cash-in, cash-out, cash transfers.

---

## Credit Note Applications

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `{ creditNoteResourceId, amount }` | `{ credits: [{ creditNoteResourceId, amountApplied }] }` | Must wrap in `credits` array |
| `amount` | `amountApplied` | NOT `amount` |

---

## Custom Fields

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `name` (in GET response) | `customFieldName` | GET returns both `customFieldName` and `name` alias. |
| `name` (in POST body) | `name` | POST accepts `name`. |
| `showOnPdf` | `printOnDocuments` | Required boolean |
| `appliesTo` | `appliesTo` (OBJECT) | `{invoices,bills,customerCredits,supplierCredits,payments,contacts,employeeClaims,fixedAssets,items,purchaseOrders,saleOrders}`. SEND IT; omit it and the field appears on nothing. An ARRAY 400s, which is what the old "do not send" note measured |
| `type` / `fieldType` / `entityType` | none (silently dropped) | Use `format`: CUSTOM = free text, ALL_* = a picklist. `datatypeCode` is derived (TEXT or LIST); there is no NUMBER/DATE/DROPDOWN field |

### Custom Field Values on Transactions

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `customFields: { "PO Number": "PO-123" }` | `customFields: [{ customFieldName: "PO Number", actualValue: "PO-123" }]` | Array of objects, NOT key-value map |

**Supported on**: invoices, bills, customer credit notes, supplier credit notes (create + update).
**NOT supported on**: journals, cash entries, cash transfers.

### Nano Classifiers (classifierConfig)

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `classifier: "Project Alpha"` | `classifierConfig: [{ resourceId, type, selectedClasses: [{ className, resourceId }], printable }]` | Array on each line item |
| `type` values | `"invoice"`, `"bill"` | Lowercase strings |

**Supported on**: line items of invoices, bills, credit notes; journal entries; cash entry details.

---

## Jaz Magic: Extraction & Autofill

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `file` | `sourceFile` | Multipart blob, same pattern as bank statement |
| `type: "BILL"` | `businessTransactionType: "BILL"` | Request accepts `INVOICE` or `BILL` only |
| Response `"BILL"` | Response `"PURCHASE"` | Response maps: `BILL` → `PURCHASE`, `INVOICE` → `SALE` |
| JSON body | multipart/form-data | FILE mode requires multipart; JSON returns 400 |
| Sync response | Async extraction | Response = upload confirmation; extraction & autofill run async |
| `status` field | `subscriptionFBPath` | Firebase path for tracking extraction progress |
| email body → save to file first | `html` + `sourceType: "HTML"` | Raw email/document HTML, rendered to PDF server-side, no file step |

**Content-Type depends on sourceType:**
- `sourceType: "FILE"` → `Content-Type: multipart/form-data` (MUST use multipart)
- `sourceType: "URL"` → `Content-Type: application/json` (JSON body works)
- `sourceType: "HTML"` → `html` field (JSON or multipart) carrying the raw HTML body (max 5 MB; rendered to PDF server-side)

---

## Bank Records

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `date` (create) | `transactionDate` | ISO date string (YYYY-MM-DD) |
| `date` (search response) | `valueDate` | Returned as ISO 8601 UTC |
| `amount` (create) | `amount` | Positive = cash-in, negative = cash-out |
| `amount` (search response) | `netAmount` | Same sign convention |
| `payer` / `payee` (create) | `payerOrPayee` | Free text |
| `payer` / `payee` (search) | `extContactName` | Search filter field |
| `reference` (search) | `extReference` | Search filter field |
| `memo` | `description` | Free text |
| `source` | `bankStatementEntrySource` | `FILE_IMPORT` or `API` (read-only) |
| `status` | `status` | `UNRECONCILED`, `RECONCILED`, `ARCHIVED`, `POSSIBLE_DUPLICATE` |

**Creating bank records**: Two methods. JSON POST via `POST /bank-records/:accountResourceId` with `{ records: [{amount, transactionDate, ...}] }` (1-100 records). Multipart via `POST /magic/importBankStatementFromAttachment` for CSV/OFX file uploads.

**Searching bank records**: `POST /bank-records/:accountResourceId/search` with filter fields: `valueDate` (DateExpression), `status` (StringExpression), `description` (StringExpression), `extContactName` (StringExpression), `extReference` (StringExpression), `netAmount` (BigDecimalExpression), `extAccountNumber` (StringExpression). Sort by `valueDate` DESC default.

---

## Schedulers

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `frequency` | `repeat` | Creation field. `"ONE_TIME"`, `"DAILY"`, `"WEEKLY"`, `"MONTHLY"`, `"YEARLY"` (`"QUARTERLY"` rejected, 422). NOT `frequency` or `interval` |
| `interval` (response) | `interval` | Response field. Shows the recurrence after creation. Different name from creation! |
| (flat payload) | `{ invoice: {...} }` or `{ bill: {...} }` | Document wrapped in type key |
| `saveAsDraft: true` | `saveAsDraft: false` | MUST be false; true causes INVALID_SALE_STATUS / INVALID_PURCHASE_STATUS |

---

## Currencies (Organization Currency List)

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `code` | `currencyCode` | **NOT `code`**; full field name is `currencyCode` |
| `name` | `currencyName` | **NOT `name`**; full field name is `currencyName` |
| `symbol` | `currencySymbol` | **NOT `symbol`**; full field name is `currencySymbol` |
| `isBase` | `baseCurrency` | Boolean, `true` only for org's base currency |
| `rateCount` | `customRateCount` | Number of org-level custom rates set for this currency |
| `{ currencyCode: "USD" }` | `{ currencies: ["USD"] }` | Enable endpoint: array of ISO codes, NOT object form |

**CRITICAL**: The `currencyCode` field in the Currency response is NOT the same as a generic `code` field. Destructuring `{ code, name, symbol }` from a currency object gives `undefined` for all three. Always use `currencyCode`, `currencyName`, `currencySymbol`.

**Enable (POST) gotchas**: Returns 400 if currency already enabled. Cannot remove currencies: one-way operation.

---

## Currency Rates

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `/organization-currencies/:code/rates` (older docs) | `/organization/currencies/:code/rates` | Nested path is the supported one; the hyphenated form still resolves but is **superseded** |
| `exchangeRate` (rate POST body) | `rate` | Just `rate`, not `exchangeRate` |
| `effectiveDate` / `valueDate` / `date` | `rateApplicableFrom` | Rate start date, `YYYY-MM-DD` only |
| `expiryDate` | `rateApplicableTo` | Optional rate end date |
| `rate` (GET response) | `rateFunctionalToSource` | Base→source rate in GET response |
| `inverseRate` | `rateSourceToFunctional` | Source→base rate in GET response |
| `currency` (GET response) | `sourceCurrencyCode` | The foreign currency code in rate response |
| `baseCurrency` (GET response) | `functionalCurrencyCode` | The org's base currency code in rate response |
| `notes` (GET response) | `notes: { date, name }` | Metadata object: `date` is the creation date, `name` is the creator |

> **Rate direction cheat-sheet**: POST `rate` = GET `rateFunctionalToSource` = "1 base → X foreign". If your data is "1 foreign → X base", **invert before POSTing**, or set `rateDirection: "SOURCE_TO_FUNCTIONAL"` and send your figure as-is, which the endpoint applies server-side (Rule 49).

**Rate POST response gotcha**: `POST /organization/currencies/:code/rates` returns `{ "data": "Rate added successfully" }`, a **plain string**, NOT a CurrencyRate object. No `resourceId` is returned. To get the rate's `resourceId` for later PUT/DELETE, follow up with GET and match by `rateApplicableFrom`.

---

## Inventory Items

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `itemUnit` / `unitName` | `unit` | String, e.g., `"pcs"`, `"box"`. REQUIRED |
| `costingMethod: "FIXED_COST"` | `costingMethod: "FIXED"` | Only `"FIXED"` or `"WAC"` |
| `purchaseAccountResourceId` (any type) | `purchaseAccountResourceId` (Inventory type!) | MUST be Inventory-type CoA account |
| `DELETE /inventory-items/:id` | `DELETE /items/:id` | Delete via items endpoint, not inventory-items |

---

## Cash Transfers

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `fromAccountResourceId` | `cashOut.accountResourceId` | Sub-object, NOT flat |
| `toAccountResourceId` | `cashIn.accountResourceId` | Sub-object, NOT flat |
| `amount` (flat) | `cashOut.amount` / `cashIn.amount` | Amount in each sub-object |
| `currency` / `exchangeRate` | DO NOT SEND | Currency and rates are derived server-side from bank account currencies |

---

## Credit Note Refunds

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `payments` wrapper | `refunds` wrapper | NOT `payments` |
| `paymentAmount` | `refundAmount` | NOT `paymentAmount` |
| `paymentMethod` | `refundMethod` | NOT `paymentMethod` |

---

## Bookmarks

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `{ name, url }` | `{ items: [{ name, value, categoryCode, datatypeCode }] }` | Array wrapper with 4 fields per item |
| `url` | `value` | General-purpose value field |
| `category` | `categoryCode` | Enum: `GENERAL_INFORMATION`, etc. |
| `type` | `datatypeCode` | Enum: `LINK`, `TEXT`, `NUMBER`, `BOOLEAN`, `DATE` |

---

## Scheduled Journals

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `journal: { journalEntries: [...] }` | `schedulerEntries: [...]` (flat) | NOT nested like invoices/bills |
| `journalEntries` | `schedulerEntries` | Different name than regular journals |
| (nested) `reference` / `valueDate` | (top-level) `reference` / `valueDate` | Flat alongside `repeat`/`startDate`/`endDate` |

---

## Reports (All Types)

| Report | Required Fields | Notes |
|--------|----------------|-------|
| Trial balance | `startDate`, `endDate` | |
| Balance sheet | `primarySnapshotDate` | Single date |
| P&L | `primarySnapshotDate`, `secondarySnapshotDate` | |
| General ledger | `startDate`, `endDate`, `groupBy: "ACCOUNT"` | |
| Cashflow | `primaryStartDate`, `primaryEndDate` | Different from other date pairs |
| Cash balance | `reportDate` | Single date, unique field name |
| AR/AP report | `endDate` | Single date |
| AR/AP summary | `startDate`, `endDate` | |
| Bank balance summary | `primarySnapshotDate` | Same as balance sheet |
| Equity movement | `primarySnapshotStartDate`, `primarySnapshotEndDate` | Yet another pair |

## Data Exports

| Export | Required Fields | Notes |
|--------|----------------|-------|
| Trial balance | `startDate`, `endDate` | Same as generate-reports |
| P&L | `startDate`, `endDate` | DIFFERENT from generate-reports (no snapshot dates) |
| General ledger | `startDate`, `endDate`, `groupBy: "ACCOUNT"` | Same as generate-reports |
| AR/AP report | `endDate` | Same as generate-reports |

---

## Pagination

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `page` | NOT SUPPORTED | Silently ignored; use `limit`/`offset` |
| `size` | NOT SUPPORTED | Silently ignored; use `limit`/`offset` |
| `pageSize` | NOT SUPPORTED | Use `limit` |
| `per_page` | NOT SUPPORTED | Use `limit` |
| `page_number` / (page number) | `offset` (default: 0) | **offset IS the page number (0-indexed)**, not a row-skip count. `offset=0` = page 1, `offset=1` = page 2; `offset=2, limit=50` returns items 100 to 149. |
| (default page size) | `limit` (default: 100) | Query param for GET, JSON body for POST /search |
| (row offset) | `offset` on the exceptions only | Exceptions, where `offset` is a 0-indexed ROW offset (next page = offset + limit): `POST /generate-reports/general-ledger` and `templated-general-ledger`, the AR/AP details reports (`ar-details-report`, `ap-details-report`, `templated-ar-details-report`, `templated-ap-details-report`), `/purchase-items` (list and search), `GET /organization/currencies/{code}/rates`, and `POST /employees/payouts/search`. |

**GET list endpoints**: `?limit=100&offset=0` (query params)
**POST /search endpoints**: `{ "limit": 100, "offset": 0 }` (JSON body)
**Min/max**: limit 1 to 1000, offset 0 to 65536
**Response**: `{ totalPages, totalElements, data: [...] }`, consistent across all endpoints

---

## Response Shape Quirks

| Endpoint | Response Shape | What You'd Expect |
|----------|---------------|-------------------|
| `GET /organization` | `{ data: [...] }` (list!) | `{ data: {...} }` (single) |
| `GET /organization/currencies` | `{ data: { data: [...] } }` | `{ data: [...] }` |
| `POST /chart-of-accounts/bulk-upsert` | `{ data: { resourceIds: [...] } }` | Individual results |
| `POST /organization/currencies` | `{ data: { resourceIds: [...] } }` | Confirmation object |
| `POST /organization/currencies/:code/rates` | `{ data: "Rate added successfully" }` (string!) | `{ data: { resourceId } }` (object) |
| `PUT /organization/currencies/:code/rates/:id` | `{ data: "Rate updated successfully" }` (string!) | `{ data: { resourceId } }` (object) |
| `GET /invoices/{id}` line items | `organizationAccountResourceId` | `accountResourceId` (POST uses `accountResourceId`) |
| `POST /invoices` (create) | `{ resourceId }` only | Full entity (minimal response!) |
| `POST /bills` (create) | `{ resourceId }` only | Full entity (minimal response!) |
| `POST /journals` (create) | `{ resourceId }` only | Full entity (minimal response!) |
| `POST /:type/:id/payments` | `{ resourceId }` only | Full entity (minimal response!) |
| Invoice/bill `amountDue` | Does NOT exist | Use `paymentRecords` array |
| Invoice/bill status | `"UNPAID"` (→ `"PAID"`) | `"APPROVED"` / `"FINALIZED"` (wrong!) |
| Journal status | `"ACTIVE"` | `"APPROVED"` / `"FINALIZED"` (wrong!) |

---

## Recommended Serialization Patterns

Battle-tested patterns from production Jaz API clients:

| Pattern | Detail |
|---------|--------|
| Serialization | `model_dump(mode="json", by_alias=True, exclude_unset=True, exclude_none=True)` |
| Alias generator | `alias_generator=to_camel` (snake_case to camelCase) |
| Date type | Python `date` type serializes to `YYYY-MM-DD` strings |
| Bill payments | Always embedded in bill creation body, never standalone |
| Bank records | JSON POST `/bank-records/:id` or multipart `/magic/importBankStatementFromAttachment`. Search via `/bank-records/:id/search`. |
| Scheduled bills | Wrapped as `{ repeat, startDate, endDate, bill: {...} }`. Field is `repeat` (NOT `frequency`/`interval`) |
| FX currency | MUST use `currency` OBJECT on ALL transaction types (invoices, bills, credit notes, journals): `{ sourceCurrency: "USD" }` (auto platform rate) or `{ sourceCurrency: "USD", exchangeRate: 0.74 }` (custom). String `currencyCode` silently ignored. `exchangeRate` = functionalToSource; invert an everyday "1 USD = 1.35 SGD" quote (Rule 49). |

---

### Quick Fix (Bulk Update) Field Mapping

| What you'd guess | Actual field | Notes |
|-------------------|-------------|-------|
| `accountResourceId` (line items) | `organizationAccountResourceId` | Quick-fix line items use GET-side field name, NOT the POST alias |
| `repeat` (schedulers) | `interval` | Quick-fix scheduler attributes use `interval`, NOT `repeat` |
| `lineItems` | `lineItemResourceIds` | Pass individual line item IDs, not the transaction resourceId |
| `schedulerResourceId` | `schedulerResourceId` | For scheduler line-item updates (in `schedulerUpdates` array) |
| `currencySettings` (cash entries) | `currencySetting` | Cash entries use SINGULAR form: `{ rateFunctionalToSource, exchangeToken }` |
| `arrayIndex` (journal-schedule line items) | `lineItemResourceId` | Journal-schedule line items use UUID, NOT zero-based index (Pattern D vs C) |

---

### Payment Record Fields

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `amount` | `paymentAmount` | Bank account currency amount (actual cash moved) |
| `appliedAmount` | `transactionAmount` | Document currency amount (applied to invoice/bill balance) |
| `paymentId` | `resourceId` | From parent document: `GET /invoices/:id` → `paymentRecords[].resourceId` |
| `cashflowId` | ≠ `resourceId` | Cashflow transaction IDs are NOT payment IDs, different entities |
| `bankAccountId` | `accountResourceId` | Bank account for the payment |
| `fee` | `feeAmount` (response) / `transactionFee` (update) | Response field is `feeAmount`, update field is `transactionFee` |
| `adjustment` (cash-leg over/underpayment) | `adjustment: { adjustmentValue, adjustmentAccountResourceId, adjustmentDescription }` | Write nested; READ back flat as `adjustmentAmount` + `adjustmentOrganizationAccountResourceId`. Bank leg only |
| `isCrossCurrency` | `crossCurrency` | Boolean, no `is` prefix |
| `currency` (string) | `currencyCode` (response) / `currency` (update: `{ sourceCurrency, exchangeRate }`) | Response is flat string, update is object |

---

### Scheduler Fields (Request vs Response Asymmetry)

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `frequency` | `repeat` (request) / `interval` (response) | POST/PUT uses `repeat`, GET returns `interval`, same values |
| `nextDate` | `nextScheduleDate` | Next scheduled execution date |
| `type` | `businessTransactionType` | `SALE`, `PURCHASE`, etc. |
| `schedule` (update) | full template | PUT accepts the full transaction template (`invoice`/`bill`/flat journal), not just schedule metadata |

---

### Nano-Classifier Fields

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `classNames` | `classes` | CREATE: `string[]`. GET response: `[{className, resourceId}]` (objects) |
| `name` | `type` | The classifier name/label is `type`, not `name` |
| `isPrintable` | `printable` | Boolean, no `is` prefix. Default `false`; most classifiers are not printable |
| `categories` | `classes` | The "categories" or "options" are called `classes` |

### Report Template Fields

| What You'd Guess | Actual API Field | Notes |
|------------------|-------------------|-------|
| `layout` / `config` | `templateConfiguration` | A JSON-encoded **string** on the wire; the Clio tools hand it over as an object |
| `name` | `templateName` | Unique per report type |
| `type` | `reportType` | UPPER_SNAKE: `PROFIT_AND_LOSS`, `VAT_LEDGER` (the tax ledger), `AGED_RECEIVABLES_SUMMARY`, ... |
| `default` | `isDefault` | One per report type; change with set-default, never on update |
| `templateId` (exports) | `templateResourceId` | On `data-exports/{type}` |
| `templateId` (templated reports) | `reportTemplateResourceId` | On `generate-reports/templated-*` |
| `reports` (pack) | `packTemplates[].templateResourceId` + `templateOrder` | Must match the layout's `includedComponents` TEMPLATE entries |

## Background Jobs

🚨 The single most dangerous trap in background-jobs:

| What You'd Use | Actual API Field | Notes |
|----------------|-----------------|-------|
| `jobId` (filter) | `resourceId` | **CRITICAL**: `filter.jobId.eq` is silently ignored, returns ALL jobs. Must use `filter.resourceId.eq`. The RESPONSE field is `jobId` but the FILTER path is `resourceId`. |
| `startedAt` (filter) | `createdAt` | `startedAt` filter is silently broken, returns null totalElements. Use `createdAt` for date range filtering. |

## Export Records

| What You'd Guess | Actual API Field | Notes |
|------------------|-----------------|-------|
| `url` / `downloadUrl` | `fileUrl` | Pre-signed S3 URL in export response. Expires ~5 min; download immediately. |
| `description` | `filterDescription` | Human-readable summary in preview response: `"2580 records \| Status in: UNPAID"` |
| Column name in `previewRows` | Column header string | `previewRows` keys are column **headers** (e.g., `"Invoice Ref #"`), not paths. Use `resolvedColumns` to map headers → paths. |

---

*Hand-maintained and not regenerated; nothing detects it going stale; provenance and precedence rules: jaz-api-reference `search-enums.md` → Provenance and staleness. Last updated: 2026-04-09. Added: Background Jobs (resourceId vs jobId critical trap, startedAt broken), Export Records (fileUrl, filterDescription, previewRows keying). Previous: 2026-03-13. Payment record fields, scheduler field asymmetry, nano-classifier fields.*
