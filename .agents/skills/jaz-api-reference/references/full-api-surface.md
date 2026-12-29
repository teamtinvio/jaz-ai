# Jaz API: Endpoint Catalog

> **The endpoints clio wraps (the REST surface is larger).** This file catalogues roughly 200
> paths, organized by resource, including undocumented endpoints, magic AI features, admin
> APIs, and advanced search/filter syntax. The committed OpenAPI spec (`spec/openapi.yaml`)
> carries 675 spec paths and 846 spec operations and is the authoritative list; check it before concluding
> an endpoint does not exist. For request/response examples of core endpoints, see
> endpoints.md.
>
> **Paths below are written without the `/api/v1` prefix.** Every one of them is really
> `/api/v1/<path>`. Recent additions not yet folded into the tables are listed at the end
> under "Additions since 2026-07-11".

---

## Auth Headers

| Header | Purpose | Format |
|--------|---------|--------|
| `x-jk-api-key` | Standard API key | `jk-` prefix + 48 hex chars |
| `x-magic-api-key` | Magic/AI endpoints | Separate key |

**Prefer OAuth through the configured CLI/MCP connection.** Direct applications use Jaz's authorization-code flow with PKCE and send the granted token as `Authorization: Bearer <access-token>`. Choose the intended organization during consent. The `x-jk-api-key` header remains supported for optional organization-key access.

---

## Core Accounting Endpoints

### Chart of Accounts
| Method | Path | Description |
|--------|------|-------------|
| GET | `/chart-of-accounts` | List all accounts |
| GET | `/chart-of-accounts/:resourceId` | Get single account |
| POST | `/chart-of-accounts` | Create single account |
| POST | `/chart-of-accounts/bulk-upsert` | Bulk create/update (max 100) |
| POST | `/chart-of-accounts/search` | Advanced search with filters |
| PUT | `/chart-of-accounts/:resourceId` | Update account |
| DELETE | `/chart-of-accounts/:resourceId` | Delete account |

### Invoices
| Method | Path | Description |
|--------|------|-------------|
| GET | `/invoices` | List invoices |
| GET | `/invoices/:resourceId` | Get single invoice |
| POST | `/invoices` | Create invoice |
| POST | `/invoices/search` | Advanced search with filters |
| PUT | `/invoices/:resourceId` | Update invoice |
| DELETE | `/invoices/:resourceId` | Delete invoice |
| GET | `/invoices/:resourceId/download` | Download PDF; `?documentType=DELIVERY_SLIP` for the delivery slip |
| POST | `/invoices/:resourceId/payments` | Record payment(s) |
| GET | `/invoices/:resourceId/payments` | List recorded payments (`{data: [...]}`) |
| POST | `/invoices/:resourceId/credits` | Apply credit note(s) |
| GET | `/invoices/:resourceId/credits` | List applied credits (**bare `[]` when none applied**, else `{TotalElements, data}`) |
| DELETE | `/invoices/:resourceId/credits/:creditsAppliedResourceId` | Reverse credit |
| GET | `/invoices/:resourceId/attachments` | List attachments |
| POST | `/invoices/:resourceId/attachments` | Upload attachment |
| DELETE | `/invoices/:resourceId/attachments/:attachmentResourceId` | Delete attachment |
| POST | `/invoices/bulk-upsert` | **Deprecated** (use `/invoices/line-items/bulk-upsert`); still works. Bulk create/update invoices, one per row (max 500); **async**, returns `{ jobId }`. Natural key: `invoiceReference`. ISO 8601 dates only. |
| POST | `/invoices/line-items/bulk-upsert` | Bulk create/update invoices with nested line items (max 500); **async**, returns `{ jobId }`. Each row takes an optional `payment` (one per invoice). |

### Bills
| Method | Path | Description |
|--------|------|-------------|
| GET | `/bills` | List bills |
| GET | `/bills/:resourceId` | Get single bill |
| POST | `/bills` | Create bill (can embed payments) |
| POST | `/bills/search` | Advanced search with filters |
| PUT | `/bills/:resourceId` | Update bill |
| DELETE | `/bills/:resourceId` | Delete bill |
| POST | `/bills/:resourceId/payments` | Record payment(s) |
| GET | `/bills/:resourceId/payments` | List recorded payments |
| POST | `/bills/:resourceId/credits` | Apply supplier credit note(s) |
| GET | `/bills/:resourceId/credits` | List applied credits |
| DELETE | `/bills/:resourceId/credits/:creditsAppliedResourceId` | Reverse credit |
| GET | `/bills/:resourceId/download` | Download PDF; `?documentType=APPROVAL_RECORD` for the approval record |
| GET | `/bills/:resourceId/attachments` | List attachments |
| POST | `/bills/:resourceId/attachments` | Upload attachment |
| DELETE | `/bills/:resourceId/attachments/:attachmentResourceId` | Delete attachment |
| POST | `/bills/bulk-upsert` | **Deprecated** (use `/bills/line-items/bulk-upsert`); still works. Bulk create/update bills, one per row (max 500); **async**, returns `{ jobId }`. Natural key: `billReference`. ISO 8601 dates only. |
| POST | `/bills/line-items/bulk-upsert` | Bulk create/update bills with nested line items (max 500); **async**, returns `{ jobId }`. Each row takes an optional `payment` (one per bill). |

### Orders (Sale Quotes, Sale Orders, Purchase Requests, Purchase Orders)
Four entities sharing one shape. Replace `{entity}` with `sale-quotes`, `sale-orders`, `purchase-requests`, or `purchase-orders`. Quotes/requests use `accept`; orders use `confirm`. See `references/orders.md`.

| Method | Path | Description |
|--------|------|-------------|
| GET | `/{entity}` | List |
| GET | `/{entity}/:resourceId` | Get single |
| POST | `/{entity}` | Create. Optional `currency { sourceCurrency, exchangeRate? }`. Sale Order links via `saleQuoteResourceId`; Purchase Order via `purchaseRequestResourceId` (parent must be issued, not a DRAFT/VOID, and in the same currency). |
| POST | `/{entity}/search` | Advanced search with filters |
| PUT | `/{entity}/:resourceId` | Update. `lineItems` edits by line `resourceId` (`deleted: true` removes; a line without one is ADDED): send every stored line once any names a resourceId. `isDraftToActiveSaleQuote` / `isDraftToActivePurchaseRequest` issue a DRAFT; `isPendingToActiveSaleOrder` / `isPendingToActivePurchaseOrder` take a PENDING order live. |
| DELETE | `/{entity}/:resourceId` | Delete a VOID record, a DRAFT quote/request or a PENDING order; void a live one first |
| POST | `/{entity}/:resourceId/void` | Void (cancel) |
| POST | `/sale-quotes\|purchase-requests/:resourceId/accept` | Accept (→ ACCEPTED) |
| POST | `/sale-orders\|purchase-orders/:resourceId/confirm` | Confirm (→ CONFIRMED) |
| GET | `/{entity}/:resourceId/download` | Download PDF. Only `/sale-orders` takes `?documentType=ORDER_CONFIRMATION\|DELIVERY_SLIP`; the others refuse `documentType` with 422 |
| POST | `/{entity}/:resourceId/fast-fix` | Quick-fix details (`{ attributes }`) |
| POST | `/{entity}/bulk-void` | Bulk void (`{ resourceIds }`) |
| POST | `/sale-quotes\|purchase-requests/bulk-accept` | Bulk accept (`{ resourceIds }`) |
| POST | `/sale-orders\|purchase-orders/bulk-confirm` | Bulk confirm (`{ resourceIds }`) |
| POST | `/{entity}/bulk-delete` | Bulk delete drafts (`{ resourceIds }`) |
| POST | `/sale-orders\|purchase-orders/line-items/bulk-upsert` | Bulk line-item upsert |

### Customer Credit Notes
| Method | Path | Description |
|--------|------|-------------|
| GET | `/customer-credit-notes` | List |
| GET | `/customer-credit-notes/:resourceId` | Get by ID |
| POST | `/customer-credit-notes` | Create |
| POST | `/customer-credit-notes/search` | Advanced search |
| PUT | `/customer-credit-notes/:resourceId` | Update |
| DELETE | `/customer-credit-notes/:resourceId` | Delete |
| GET | `/customer-credit-notes/:resourceId/download` | Download PDF |
| POST | `/customer-credit-notes/:resourceId/refunds` | Record refund(s) |
| GET | `/customer-credit-notes/:resourceId/refunds` | List refunds |
| POST | `/customer-credit-notes/bulk-upsert` | Bulk create/update (max 500); **async**, returns `{ jobId }`. Natural key: `creditNoteReference`. Each row takes an optional `payment`, recorded as a refund. |

### Supplier Credit Notes
| Method | Path | Description |
|--------|------|-------------|
| GET | `/supplier-credit-notes` | List |
| GET | `/supplier-credit-notes/:resourceId` | Get by ID |
| POST | `/supplier-credit-notes` | Create |
| POST | `/supplier-credit-notes/search` | Advanced search |
| PUT | `/supplier-credit-notes/:resourceId` | Update |
| DELETE | `/supplier-credit-notes/:resourceId` | Delete |
| POST | `/supplier-credit-notes/:resourceId/refunds` | Record refund(s) |
| GET | `/supplier-credit-notes/:resourceId/refunds` | List refunds |
| POST | `/supplier-credit-notes/bulk-upsert` | Bulk create/update (max 500); **async**, returns `{ jobId }`. Natural key: `creditNoteReference`. Each row takes an optional `payment`, recorded as a refund. |

### Journals
| Method | Path | Description |
|--------|------|-------------|
| GET | `/journals` | List |
| GET | `/journals/:resourceId` | Get by ID |
| POST | `/journals` | Create |
| POST | `/journals/search` | Advanced search |
| PUT | `/journals/:resourceId` | Update |
| DELETE | `/journals/:resourceId` | Delete |
| GET | `/journals/:resourceId/attachments` | List attachments |
| POST | `/journals/:resourceId/attachments` | Upload attachment |
| DELETE | `/journals/:resourceId/attachments/:attachmentResourceId` | Delete attachment |
| POST | `/journals/bulk-upsert` | Bulk create manual journals (max 500); **async**, returns `{ jobId }`. `journalReference` (NOT `reference`): one already in use posts a second journal, never an update. Legs are `journalEntries[]`, each `organizationAccountResourceId` + exactly one of `debitAmount`/`creditAmount`. Omitted `taxInclusion` means amounts include tax (single create adds it on top). ISO 8601 dates only. |

### Cash Entries
| Method | Path | Description |
|--------|------|-------------|
| POST | `/cash-in-entries` | Create cash-in |
| GET | `/cash-in-entries` | List cash-in |
| GET | `/cash-in-entries/:resourceId` | Get cash-in by ID |
| PUT | `/cash-in-entries/:resourceId` | Update cash-in |
| POST | `/cash-out-entries` | Create cash-out |
| GET | `/cash-out-entries` | List cash-out |
| GET | `/cash-out-entries/:resourceId` | Get cash-out by ID |
| PUT | `/cash-out-entries/:resourceId` | Update cash-out |
| POST | `/cash-transfers` | Create cash transfer |
| GET | `/cash-transfers` | List cash transfers |
| GET | `/cash-transfers/:resourceId` | Get transfer by ID |
| POST | `/cashflow-transactions/search` | Search all cash transactions |
| DELETE | `/cash-entries/:resourceId` | Delete any cash entry |

### Transfer Trial Balance
| Method | Path | Description |
|--------|------|-------------|
| POST | `/transfer-trial-balance` | Create opening balance entries (always ACTIVE, reference auto-generated, uses `journalEntries`) |

### Payments (Generic)
| Method | Path | Description |
|--------|------|-------------|
| GET | `/payments/:resourceId` | Get payment record; returns `{data: PaymentRecord}` |
| PUT | `/payments/:resourceId` | Update payment; returns `{data: PaymentRecord}` |
| DELETE | `/payments/:resourceId` | Delete/void payment |
| GET | `/payments/:resourceId/download` | Download PDF: receipt (invoice payment), payment advice (bill payment) or refund document (credit note refund) |

**Note**: Payment resourceIds come from parent documents (`GET /invoices/:id` → `paymentRecords[].resourceId`). Cashflow transaction IDs from `POST /cashflow-transactions/search` are NOT the same.

### Bank Records
| Method | Path | Description |
|--------|------|-------------|
| POST | `/bank-records/:accountResourceId` | Create bank records (JSON POST) |
| POST | `/bank-records/:accountResourceId/search` | Search bank entries |
| POST | `/magic/importBankStatementFromAttachment` | Import bank statement (multipart, see endpoints-banking-magic.md) |

### Bank Accounts (Convenience)
| Method | Path | Description |
|--------|------|-------------|
| GET | `/bank-accounts` | List bank-type CoA accounts |
| GET | `/bank-accounts/:resourceId` | Get bank account by ID |

### Bank Rules
| Method | Path | Description |
|--------|------|-------------|
| POST | `/bank-rules` | Create bank rule |
| GET | `/bank-rules` | List bank rules |
| GET | `/bank-rules/:resourceId` | Get bank rule by ID |
| PUT | `/bank-rules/:resourceId` | Update bank rule |
| DELETE | `/bank-rules/:resourceId` | Delete bank rule |
| POST | `/bank-rules/search` | Search bank rules |

### Auto-Reconciliation
| Method | Path | Description |
|--------|------|-------------|
| POST | `/search-magic-reconciliation` | Search auto-reconciliation suggestions |

### Reconciliations (write-side actions)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/reconciliations/quick-reconcile` | **Async**, returns `{ jobId }`. Bulk match bank entries to journals (max 500). |
| POST | `/reconciliations/bank-rule` | **Async**, returns `{ jobId }`. Apply a bank rule to a batch of entries (max 500). |
| POST | `/reconciliations/direct-cash-entry` | **Sync**. Reconcile a bank entry with a single cash-in/cash-out line. Direction inferred from entry sign. |
| POST | `/reconciliations/cash-journal` | **Sync**. Multi-line cashflow journal (max 200 lines). |
| POST | `/reconciliations/manual-journal` | **Sync**. Double-entry manual journal; bank-side leg auto-added by API. |
| POST | `/reconciliations/cash-transfer` | **Sync**. Inter-account transfer. `amount` required only for cross-currency transfers. |
| POST | `/reconciliations/invoice-receipt` | **Sync (AR)**. Creates an invoice and auto-reconciles to the bank entry. |
| POST | `/reconciliations/bill-receipt` | **Sync (AP)**. Creates a bill and auto-reconciles to the bank entry. |
| POST | `/reconciliations/with-payments` | **Sync**. One bank entry against EXISTING open bills/invoices (creates the payment) and/or existing payments. |
| POST | `/reconciliations/match-to-transaction` | **Sync**. 1-100 bank entries (same account, same direction) against ONE open invoice, bill or credit note; one payment per entry, all or nothing. |
| POST | `/reconciliations/learned-prediction` | **Sync**. Accept a learned-prediction suggestion; payload passed verbatim from the suggestion. |
| POST | `/reconciliations/magic-match` | **Sync, bulk**. Accept magic suggestions (max 500); returns `{ reconciled[], failed[] }`. |
| POST | `/reconciliations/unapplied-payment` | **Sync**. Record an unapplied payment for the bank entry and match the two; amount, when sent, must equal the entry's. |
| POST | `/reconciliations/reset` | **Sync, bulk**. Undo: unlink entries (1-500); the matched record stays, listed in `linkedRecords`. |

Confirm reconciled state (`search_bank_records`) before retrying a call whose answer was lost. Most fields prefill from the bank entry when omitted.

### Drafts (server-side bulk lifecycle)
**One batch can mix any combination** of `SALE` (invoice), `PURCHASE` (bill), `SALE_CREDIT_NOTE`, `PURCHASE_CREDIT_NOTE`. No per-type endpoints. Max 500 items per call. Journals are NOT in the enum (separate approval flow).

| Method | Path | Description |
|--------|------|-------------|
| POST | `/drafts/validate` | **Sync**. Check up to 500 drafts in ONE call: per-item errors, line items and totals, and signals (possible duplicate, total outside the contact's range, new currency / terms / tax, a line on an account or item the contact has not used). No state change. Safe to call repeatedly. |
| POST | `/drafts/convert-to-active` | **Async**, returns `{ jobId }`. Promote up to 500 drafts to ACTIVE in ONE call. NOT idempotent on already-promoted drafts. |
| POST | `/drafts/submit-for-approval` | **Async**, returns `{ jobId }`. Route up to 500 drafts into approval workflow in ONE call. NOT idempotent on drafts with in-flight approval. |

Body for all three: `{ items: [{btResourceId: "<uuid>", btType: "SALE|PURCHASE|SALE_CREDIT_NOTE|PURCHASE_CREDIT_NOTE"}] }`.

---

## Entity Endpoints

### Contacts
| Method | Path | Description |
|--------|------|-------------|
| GET | `/contacts` | List |
| GET | `/contacts/:resourceId` | Get by ID |
| POST | `/contacts` | Create |
| POST | `/contacts/search` | Advanced search |
| PUT | `/contacts/:resourceId` | Update |
| DELETE | `/contacts/:resourceId` | Delete |
| GET | `/contacts/:resourceId/signals?btType=` | The contact's usual values for one transaction type, open balance, and billing rhythm when regular. Read-only. |
| POST | `/contacts/bulk-upsert` | Bulk create/update contacts (max 500); **async**, returns `{ jobId }`. Poll `/background-jobs/search` with `filter.resourceId`. |

### Contact Groups
| Method | Path | Description |
|--------|------|-------------|
| GET | `/contact-groups` | List |
| GET | `/contact-groups/:resourceId` | Get by ID |
| POST | `/contact-groups` | Create |
| POST | `/contact-groups/search` | Advanced search |
| PUT | `/contact-groups/:resourceId` | Update: membership field is `associatedContactResourceIds`, not `contactResourceIds` |
| DELETE | `/contact-groups/:resourceId` | Delete |

### Items
| Method | Path | Description |
|--------|------|-------------|
| GET | `/items` | List standard items |
| GET | `/items/:resourceId` | Get item by ID |
| POST | `/items` | Create standard item (requires `itemCode`, `appliesToSale`/`appliesToPurchase`) |
| PUT | `/items/:resourceId` | Update item |
| DELETE | `/items/:resourceId` | Delete item |
| POST | `/items/search` | Advanced search with filters |
| POST | `/items/bulk-upsert` | Bulk create/update items (max 500) |
| POST | `/inventory-items` | Create inventory item (needs `name`, `itemCode`, `unit`, `costingMethod`, `cogsResourceId` (Direct Costs), `purchaseAccountResourceId` (Inventory), `saleAccountResourceId`, `blockInsufficientDeductions`) |
| GET | `/inventory-items` | List inventory items |
| GET | `/inventory-item-balance/:resourceId` | Get inventory balance |
| GET | `/inventory-balances/:balanceStatus` | List by status: `ALL`, `AVAILABLE`, `FULLY_DRAWN` (empty = 404) |
| DELETE | (use `/items/:id`) | Delete inventory items via standard items endpoint |

### Tax Profiles
| Method | Path | Description |
|--------|------|-------------|
| GET | `/tax-profiles` | List |
| GET | `/tax-profiles/:resourceId` | Get by ID |
| POST | `/tax-profiles` | Create |
| POST | `/tax-profiles/search` | Advanced search |
| PUT | `/tax-profiles/:resourceId` | Update |
| DELETE | `/tax-profiles/:resourceId` | Delete |
| GET | `/tax-types` | List all tax types |

### Tags
| Method | Path | Description |
|--------|------|-------------|
| GET | `/tags` | List |
| GET | `/tags/:resourceId` | Get by ID |
| POST | `/tags` | Create |
| POST | `/tags/search` | Advanced search |
| PUT | `/tags/:resourceId` | Update |
| DELETE | `/tags/:resourceId` | Delete |

### Custom Fields
| Method | Path | Description |
|--------|------|-------------|
| GET | `/custom-fields` | List |
| GET | `/custom-fields/:resourceId` | Get by ID |
| POST | `/custom-fields` | Create |
| POST | `/custom-fields/search` | Advanced search |
| PUT | `/custom-fields/:resourceId` | Update: full replace of `appliesTo`+`printOnDocuments`; omitting either resets it |
| DELETE | `/custom-fields/:resourceId` | Delete |

---

## Organization & Currency Endpoints

### Organization
| Method | Path | Description |
|--------|------|-------------|
| GET | `/organization` | Get org details (returns LIST) |
| GET | `/me` | Test API key (health check) |

### Transaction Defaults (numbering and defaults per transaction family)
| Method | Path | Description |
|--------|------|-------------|
| GET | `/references/next?type=` | The next document number in a family's series (does not reserve it) |
| GET | `/transaction-defaults/:family` | A family's defaults: numbering, due date term, notes, currency, line item account/tax/columns, payment settings, toggles |
| PUT | `/transaction-defaults/:family` | Change some of them; fields left out keep their values |

### Currencies (via /organization/currencies)
| Method | Path | Description |
|--------|------|-------------|
| GET | `/organization/currencies` | List enabled currencies |
| POST | `/organization/currencies` | Enable currencies (array format) |
| GET | `/organization/currencies/:currencyCode` | Get by code |
| DELETE | `/organization/currencies/:currencyCode` | Disable currency |

### Currency Rates (via /organization/currencies)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/organization/currencies/:currencyCode/rates` | Set custom rate |
| GET | `/organization/currencies/:currencyCode/rates` | List rates |
| GET | `/organization/currencies/:currencyCode/rates/:resourceId` | Get rate |
| PUT | `/organization/currencies/:currencyCode/rates/:resourceId` | Update rate |
| DELETE | `/organization/currencies/:currencyCode/rates/:resourceId` | Delete rate |
| POST | `/organization/currencies/rates/bulk-upsert` | Bulk create exchange rates (max 500, auto-enables currencies) |

**Path note**: rate management, enable/disable and bulk-upsert all live under the nested `/organization/currencies` family. The older hyphenated `/organization-currencies/...` rate paths still resolve but are **superseded**. Use the nested form; do not rely on the hyphenated one being documented. POST body: `{ "rate": 0.74, "rateApplicableFrom": "YYYY-MM-DD" }` (rate = 1 base → X foreign; see endpoints-master-data.md for direction details). Base currency rates return 400. See endpoints-master-data.md for full examples.

---

## Scheduling Endpoints

### Scheduled Invoices
| Method | Path | Description |
|--------|------|-------------|
| POST | `/scheduled/invoices` | Create |
| GET | `/scheduled/invoices` | List |
| GET | `/scheduled/invoices/:resourceId` | Get by ID |
| PUT | `/scheduled/invoices/:resourceId` | Update |
| DELETE | `/scheduled/invoices/:resourceId` | Delete |
| POST/GET/DELETE | `/scheduled/invoices/:resourceId/attachments[/:fileId]` | Attachment CRUD |

### Scheduled Bills
| Method | Path | Description |
|--------|------|-------------|
| POST | `/scheduled/bills` | Create |
| GET | `/scheduled/bills` | List |
| GET | `/scheduled/bills/:resourceId` | Get by ID |
| PUT | `/scheduled/bills/:resourceId` | Update |
| DELETE | `/scheduled/bills/:resourceId` | Delete |
| POST/GET/DELETE | `/scheduled/bills/:resourceId/attachments[/:fileId]` | Attachment CRUD |

### Scheduled Journals
| Method | Path | Description |
|--------|------|-------------|
| POST | `/scheduled/journals` | Create |
| GET | `/scheduled/journals` | List |
| GET | `/scheduled/journals/:resourceId` | Get by ID |
| PUT | `/scheduled/journals/:resourceId` | Update |
| DELETE | `/scheduled/journals/:resourceId` | Delete |
| POST/GET/DELETE | `/scheduled/journals/:resourceId/attachments[/:attachmentResourceId]` | Attachment CRUD |

### Scheduled Subscriptions (Recurring Invoices)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/scheduled/subscriptions` | Create |
| GET | `/scheduled/subscriptions` | List |
| GET | `/scheduled/subscriptions/:resourceId` | Get by ID |
| PUT | `/scheduled/subscriptions/:resourceId` | Update |
| DELETE | `/scheduled/subscriptions/:resourceId` | Delete |
| PUT | `/scheduled/cancel-subscriptions/:resourceId` | Cancel (soft delete) |
| POST/GET/DELETE | `/scheduled/subscriptions/:resourceId/attachments[/:fileId]` | Attachment CRUD |

### Search All Scheduled
| Method | Path | Description |
|--------|------|-------------|
| POST | `/scheduled-transaction/search` | Search all scheduled items |

**Response shape note**: Scheduler GET returns `interval` field (not `repeat`). POST/PUT uses `repeat`. PUT accepts the full transaction template (not just schedule metadata).

---

## Reports & Exports

### Generate Reports (interactive)
| Method | Path |
|--------|------|
| POST | `/generate-reports/trial-balance` |
| POST | `/generate-reports/balance-sheet` |
| POST | `/generate-reports/profit-and-loss` |
| POST | `/generate-reports/cashflow` |
| POST | `/generate-reports/general-ledger` |
| POST | `/generate-reports/cash-balance` |
| POST | `/generate-reports/vat-ledger` |
| POST | `/generate-reports/ar-report` |
| POST | `/generate-reports/ap-report` |
| POST | `/generate-reports/ar-summary-report` |
| POST | `/generate-reports/ap-summary-report` |
| POST | `/generate-reports/bank-balance-summary` |
| POST | `/generate-reports/bank-reconciliation-summary` |
| POST | `/generate-reports/bank-reconciliation-details` |
| POST | `/generate-reports/equity-movement` |
| POST | `/generate-reports/fixed-assets-summary` |
| POST | `/generate-reports/fixed-assets-recon-summary` |
| POST | `/generate-reports/loans-summary`, `/loans-roll-forward`, `/loans-related-party`, `/loans-interest`, `/loans-maturity-analysis`, `/loans-recon-summary` |
| POST | `/generate-reports/templated-*` | Templated versions of above |
| GET | `/ledger/highlights` | GL summary metadata (counts, date range, currencies) |
| POST | `/ledger/find-fix/transactions/preview` | Ledger Find & Fix: find records across types, plan a contact, date, capsule or tag change (rule 107a) |
| POST | `/ledger/find-fix/line-items/preview` | Ledger Find & Fix for line items: plan an account or classifier change |
| POST | `/ledger/find-fix/apply` | Apply a Ledger Find & Fix preview once |

### Data Exports (downloadable)
| Method | Path |
|--------|------|
| POST | `/data-exports/trial-balance` |
| POST | `/data-exports/balance-sheet` |
| POST | `/data-exports/profit-and-loss` |
| POST | `/data-exports/cashflow` |
| POST | `/data-exports/general-ledger` |
| POST | `/data-exports/sales-summary` |
| POST | `/data-exports/purchase-summary` |
| POST | `/data-exports/journal-summary` |
| POST | `/data-exports/ar-report` |
| POST | `/data-exports/ap-report` |
| POST | `/data-exports/ar-details-report` |
| POST | `/data-exports/ap-details-report` |
| POST | `/data-exports/bank-reconciliation-*` |
| POST | `/data-exports/fixed-assets-*` |
| POST | `/data-exports/loans-register`, `/data-exports/loans-reconciliation-summary` |
| POST | `/data-exports/sales-book` |
| POST | `/data-exports/purchase-book` |
| POST | `/data-exports/cash-receipt-book` |
| POST | `/data-exports/cash-disbursement-book` |
| POST | `/data-exports/general-journal-book` |
| POST | `/data-exports/general-ledger-book` |

### Report Packs
| Method | Path | Description |
|--------|------|-------------|
| POST | `/generate-report-packs-pdf` | Render a report pack as one PDF or Word document; answers a 30-minute link (can take minutes) |

### Statement of Account
| Method | Path | Description |
|--------|------|-------------|
| POST | `/statement-of-account-export` | Generate SOA for contact |

---

## Magic/AI Endpoints (x-magic-api-key)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/magic/createBusinessTransactionFromAttachment` | **Jaz Magic: Extraction & Autofill.** Upload PDF/JPG → full extraction pipeline (OCR, line items, contact matching, CoA ML learning) → draft transaction with all fields autofilled. Supports `INVOICE`, `BILL`, `CUSTOMER_CREDIT_NOTE`, `SUPPLIER_CREDIT_NOTE`, `SALE_QUOTE`, `SALE_ORDER`, `PURCHASE_REQUEST`, `PURCHASE_ORDER` (orders land PENDING). Max 10 MB; optional `internalNotes` (max 3000). FILE mode = multipart (`sourceFile` blob), URL mode = JSON (`sourceURL`). Async: returns `workflowResourceId` for tracking via workflow search. Request maps: `INVOICE`→`SALE`, `BILL`→`PURCHASE`, `CUSTOMER_CREDIT_NOTE`→`SALE_CREDIT_NOTE`, `SUPPLIER_CREDIT_NOTE`→`PURCHASE_CREDIT_NOTE`. |
| POST | `/magic/workflows/search` | **Workflow search.** Track magic upload status across BT extractions and bank imports. Filter by `resourceId`, `documentType` (SALE/PURCHASE/SALE_CREDIT_NOTE/PURCHASE_CREDIT_NOTE/SALE_QUOTE/SALE_ORDER/PURCHASE_REQUEST/PURCHASE_ORDER/BANK_STATEMENT), `status` (SUBMITTED/PROCESSING/COMPLETED/FAILED), `fileName`, `fileType`, `createdAt`. Response includes `businessTransactionDetails.businessTransactionResourceId` (the draft BT ID) when COMPLETED. |
| POST | `/magic/importBankStatementFromAttachment` | Convert bank statement → entries |

---

## Additional Resources

### Capsules (Workspaces)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/capsules` | Create workspace |
| GET | `/capsules` | List |
| GET | `/capsules/:resourceId` | Get by ID |
| POST | `/capsules/search` | Search |
| PUT | `/capsules/:resourceId` | Update |
| DELETE | `/capsules/:resourceId` | Delete |
| POST | `/moveTransactionCapsules` | Move transactions between capsules |
| POST | `/move-transaction-capsules` | Kebab-case alias (same handler) |

### Capsule Types
| Method | Path | Description |
|--------|------|-------------|
| POST | `/capsuleTypes` | Create capsule type |
| GET | `/capsuleTypes` | List |
| GET | `/capsuleTypes/:resourceId` | Get by ID |
| POST | `/capsuleTypes/search` | Search |
| PUT | `/capsuleTypes/:resourceId` | Update |
| DELETE | `/capsuleTypes/:resourceId` | Delete |
| n/a | `/capsule-types/*` | Kebab-case aliases for all above (same handlers) |

### Fixed Assets
| Method | Path | Description |
|--------|------|-------------|
| POST | `/fixed-assets` | Create (requires `purchaseDate` + `depreciationStartDate`) |
| GET | `/fixed-assets` | List |
| GET | `/fixed-assets/:resourceId` | Get by ID |
| POST | `/fixed-assets/search` | Search |
| PUT | `/fixed-assets/:resourceId` | Update |
| DELETE | `/fixed-assets/:resourceId` | Delete |
| POST | `/mark-as-sold/fixed-assets` | Mark as sold |
| POST | `/undo-disposal/fixed-assets/:resourceId` | Undo disposal |
| POST | `/discard-fixed-assets/:resourceId` | Discard |
| POST | `/transfer-fixed-assets` | Transfer between entities |
| POST | `/close-out/fixed-assets/:resourceId` | Stop depreciating from a month-end, keep the asset (body `closeOutDate`); status `CLOSED_OUT` |
| POST | `/reopen/fixed-assets/:resourceId` | Undo a close-out; no body |
| GET | `/fixed-assets/totals` | Register totals as at `endDate` |
| GET | `/fixed-assets/disposal-totals` | Disposed-asset totals as at `endDate` |
| GET | `/fixed-assets/:resourceId/schedule` | Depreciation schedule (`viewDate`) |
| POST | `/fixed-assets/eligible-lines/search` | Unclaimed bill and journal lines on Fixed Asset accounts; `limit` counts documents |
| POST | `/fixed-assets/bulk-update` | Bulk update (max 500); **async**, returns `{ jobId }`. The route replaces each row in full; the clio tool and CLI merge each row over the stored asset first |
| POST | `/fixed-assets/bulk-upsert` | Bulk create/update fixed assets (max 500); **async**, returns `{ jobId }`. Natural key: `reference`. Each row needs `registrationType` (NEW \| TRANSFER) + `typeCode`. |

### Fixed Asset Types
| Method | Path | Description |
|--------|------|-------------|
| POST | `/fixed-assets-types/search` | Search fixed asset types |

### Deferrals (prepaid expenses and deferred revenue)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/deferrals/search` | Search deferrals (`viewStatus`, `endDate` as-at, `query`) |
| GET | `/deferrals`, `/deferrals/:resourceId` | List, get |
| POST | `/deferrals` | Create; `saveAsDraft` defaults true; amount comes from the source lines |
| PUT | `/deferrals/:resourceId` | Partial update; `isDraftToActive` activates |
| DELETE | `/deferrals/:resourceId` | Delete any status |
| POST | `/close-out/deferrals/:resourceId` | Stop releasing after `closeOutDate`; posts nothing |
| POST | `/reopen/deferrals/:resourceId` | Undo a close-out; no body |
| GET | `/deferrals/totals` | Totals as at `endDate`; pass `category` |
| GET | `/deferrals/:resourceId/schedule` | Release rows (`viewDate`) |
| POST | `/deferrals/eligible-lines/search` | Unclaimed lines on deferral accounts; `limit` counts documents |
| POST | `/deferrals/preview-custom-schedule` | Check custom release ranges; saves nothing |
| POST | `/deferrals/bulk-upsert` | Bulk create (max 500); **async**, returns `{ jobId }` |
| POST | `/deferrals/bulk-update` | Bulk partial update (max 500); **async**, returns `{ jobId }` |
| POST | `/deferral-types/search`, `/deferral-accounts/search` | Types, deferral accounts |
| PUT | `/deferral-accounts` | Mark or unmark deferral accounts |
| POST | `/generate-reports/deferrals-summary`, `/generate-reports/deferrals-recon-summary` | Roll-forward, register vs ledger |
| POST | `/data-exports/deferrals-register`, `/data-exports/deferrals-reconciliation-summary` | Exports |

### Leases (IFRS 16)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/leases` | Create; `saveAsDraft` defaults true. `discountRate` is % per month |
| POST | `/leases/search` | Search; body `viewStatus` and `endDate` (as-at). `query` answers 400 |
| GET | `/leases/:resourceId` | Get one, figures as at today |
| PUT | `/leases/:resourceId` | Partial update; `reference` required; `isDraftToActive` |
| DELETE | `/leases/:resourceId` | Delete any status |
| GET | `/leases/:resourceId/schedule` | Schedule (`viewDate`) |
| GET | `/leases/totals` | Liability and right-of-use value as at `endDate`; no restoration provision |
| POST | `/leases/preview-rent-schedule` | Check rent ranges (`COMPLETE`/`INCOMPLETE`) |
| POST | `/leases/calculate-flat-rate` | Hire purchase flat rate to monthly `discountRate` |
| POST | `/leases/calculate-termination` | Termination preview |
| POST | `/leases/bulk-update` | Bulk partial update (max 500); **async**, returns `{ jobId }` |
| POST | `/close-out/leases/:resourceId` | Stop posting, keep balances (body `closeOutDate`) |
| POST | `/reopen/leases/:resourceId` | Undo a close-out; no body |
| POST | `/terminate/leases/:resourceId` | Take off the books at a month-end, posting the gain or loss |
| POST | `/undo-termination/leases/:resourceId` | Undo a termination; no body |
| POST | `/lease-types/search` | Lease types; `query` answers 400 |
### Payruns, payslips, payrun settings and employee pay
Needs the Payruns module (402 without it) and an Employees admin user. Searches take `filter` only (`query` answers 400).

| Method | Path | Description |
|--------|------|-------------|
| POST | `/pay-types`, `/pay-types/search` | Create, search pay types (what a payslip pays or deducts) |
| GET, PUT, DELETE | `/pay-types/:resourceId` | Get, partial update, delete (`PAY_TYPE_IN_USE`: set INACTIVE) |
| POST | `/payrun-posting-rules`, `/payrun-posting-rules/search` | Create, search payrun posting rules (not claim posting rules) |
| GET, PUT, DELETE | `/payrun-posting-rules/:resourceId` | Get, partial update, delete; the default cannot be unset or deleted; chosen at finalize |
| POST | `/pay-profiles`, `/pay-profiles/search` | Create, search pay profiles (frequency, currency, lines) |
| GET, PUT, DELETE | `/pay-profiles/:resourceId` | Get, partial update (`payTypeLines` replaces all), delete |
| POST | `/employee-pay-details`, `/employee-pay-details/search` | Create (a raise is a new one), search (`inForceOn`) |
| POST | `/employee-pay-details/bulk-create` | Up to 500; answers 200 with a result per row |
| PUT | `/employee-pay-details/:resourceId` | Correct in place or end the pay; no GET or DELETE |
| POST | `/payruns`, `/payruns/search` | Create a draft payrun (`currencyCode` and `reference` required; the run keeps its reference, which an update changes but never clears or blanks; `populate`, `saveAsDraft`, `idempotencyKey`), search (`payslip` beside `filter`) |
| GET, PUT, DELETE | `/payruns/:resourceId` | Get with payslips, partial update (draft; template and attachments once approved), delete a draft, rejected, cancelled or void run |
| POST | `/payruns/bulk/delete` | Delete several draft, rejected, cancelled or void runs; a 202 job |
| POST | `/payruns/:resourceId/submit`, `/payruns/bulk/submit` | Submit a draft for approval (FOR_APPROVAL, locked) after approve's checks; several as a 202 job |
| POST | `/payruns/:resourceId/approve`, `/payruns/bulk/approve` | Approve a draft or a run waiting for approval (PROCESSED, locked); several as a 202 job |
| POST | `/payruns/:resourceId/request-changes`, `/payruns/bulk/request-changes` | Send a run waiting for approval back to DRAFT with a `message` (`changesRequested`); several as a 202 job |
| POST | `/payruns/:resourceId/reject`, `/payruns/bulk/reject` | Reject a run waiting for approval for good (`rejectionReason` optional, one for all in bulk); several as a 202 job |
| POST | `/payruns/:resourceId/cancel`, `/payruns/bulk/cancel` | Cancel a draft or a run waiting for approval for good (`cancellationReason`, one for all in bulk); several as a 202 job |
| POST | `/payruns/:resourceId/employees`, `/payruns/:resourceId/employees/remove` | Add (empty payslip if no pay), remove employees |
| PUT | `/payruns/:resourceId/lines` | Replace payslips' lines (draft) |
| POST | `/payruns/:resourceId/populate`, `/payruns/:resourceId/populate/preview` | Fill from pay profiles; preview saves nothing |
| POST | `/payruns/:resourceId/validate`, `/payruns/:resourceId/preview-journal` | Check an approved run and preview its journal; a 200 reply with `valid` and `errors` |
| POST | `/payruns/:resourceId/finalize`, `/payruns/bulk/finalize` | Post the journal of an approved run with a posting rule or the default (idempotent); several as a 202 job |
| POST | `/payruns/:resourceId/unpost`, `/payruns/:resourceId/void` | Back to PROCESSED (no body); cancel an approved run for good (`voidReason`) |
| POST | `/payruns/:resourceId/payouts/preview`, `/payruns/:resourceId/payouts` | Preview and record payouts (`payoutMethod` `RECORD` only in clio); the second is a 202 job |
| POST | `/payruns/payouts/:journalResourceId/void` | Void a recorded payout (`voidReason`) |
| POST | `/payslips/search`; GET `/payslips/:resourceId` | Search, get (PDF link in `generatedDocuments`) |
| POST | `/payslips/:resourceId/refresh`, `/payruns/:resourceId/payslips/refresh` | Rebuild one or several draft payslips from current pay (the second is not in the public spec yet) |
| POST | `/payruns/:resourceId/payslips/generate` | Make PDFs again for a finalized run; a 202 job |


### Loans
| Method | Path | Description |
|--------|------|-------------|
| POST | `/loans` | Create (draft by default; `reference` required) |
| GET | `/loans`, `/loans/:resourceId` | List, get |
| POST | `/loans/search` | Search (`viewStatus`, `endDate`; no `query`) |
| PUT | `/loans/:resourceId` | Partial update; `isDraftToActive` |
| DELETE | `/loans/:resourceId` | Delete |
| GET | `/loans/totals` | Totals as at `endDate` |
| GET | `/loans/:resourceId/schedule`, `/events`, `/ledger` | Repayment schedule, events (latest first), on-demand ledger |
| POST | `/loans/preview-schedule` | Schedule from terms, saves nothing |
| POST | `/loans/bulk-upsert`, `/loans/bulk-update` | Bulk create ACTIVE / bulk update (max 500); **async**, `{ jobId }` |
| POST | `/close-out/loans/:resourceId`, `/reopen/loans/:resourceId` | Stop posting from a month-end, reverse |
| POST | `/loans/calculate-{drawdown,prepayment,rate-change,capitalization,payment-holiday,restructure,settlement,forgiveness,conversion,opening-balance}` | Event previews, save nothing |
| POST | `/record-drawdown/loans/:id`, `/prepay/loans/:id`, `/change-rate/loans/:id`, `/capitalize-interest/loans/:id`, `/payment-holiday/loans/:id`, `/restructure/loans/:id`, `/settle/loans/:id`, `/forgive/loans/:id`, `/convert-to-shares/loans/:id`, `/refinance/loans/:id`, `/reclassify-as-current/loans/:id`, `/undo-event/loans/:id` | Record an event |
| GET/POST | `/loan-types`, `/loan-types/search`, `/loan-types/:resourceId` | Loan types |

### Purchase Items
| Method | Path | Description |
|--------|------|-------------|
| POST | `/purchase-items/search` | Search purchase items |

### Nano Classifiers (Tracking Categories)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/nano-classifiers` | Create: `classes: string[]`, `printable: boolean` (default `false`) |
| GET | `/nano-classifiers` | List |
| GET | `/nano-classifiers/:resourceId` | Get by ID, **double-wrapped**: `{data: {data: [...], totalElements, totalPages}}` |
| PUT | `/nano-classifiers/:resourceId` | Update |
| DELETE | `/nano-classifiers/:resourceId` | Delete |
| POST | `/nano-classifiers/search` | Search |

**Response shape note**: GET single is double-wrapped. GET/LIST response returns classes as `[{className, resourceId}]` objects, while CREATE accepts plain `string[]`.

### Organization Report Templates
| Method | Path | Description |
|--------|------|-------------|
| GET | `/organization-report-template` | List every template (rows under `reportTemplates`; ignores paging) |
| GET | `/organization-report-template/:resourceId` | Get one |
| POST | `/organization-report-template/search` | Search (no `and` / `or` or name sort; Clio filters the list instead) |
| GET | `/organization-report-template/default-configuration` | The default layout a new template of a report type starts from |
| POST | `/organization-report-template` | Create (layout defaults to the system layout; a pack needs its layout and `packTemplates`) |
| PUT | `/organization-report-template/:resourceId` | Rename, replace the layout, or replace a pack's reports |
| POST | `/organization-report-template/:resourceId/set-default` | Make it its report type's default (every export then uses it) |
| DELETE | `/organization-report-template/:resourceId` | Delete (refused for a type's default) |

Layouts, `edits` and measured quirks: `report-templates.md`.

### PDF Templates
| Method | Path | Description |
|--------|------|-------------|
| POST | `/pdf-templates/search` | Search (layouts included; `offset` is a page, 20 a page; defaults first) |
| GET | `/pdf-templates/:resourceId` | Get one, with its whole layout (`templateSettings`, an object) |
| GET | `/pdf-templates/styles` | The style codes a template of `templateType` takes |
| POST | `/pdf-templates` | Create (layout and style default to the type's default template; never the default) |
| PUT | `/pdf-templates/:resourceId` | Rename, replace the layout, change style or page order; `isDefault: true` makes it the default |
| POST | `/pdf-templates/bulk-delete` | Delete up to 100, all or none (never the last of a type, never a locked one) |

Layout keys, the `settings` merge and refusals: `pdf-templates.md`.

### Email Templates
| Method | Path | Description |
|--------|------|-------------|
| GET | `/email-templates` | List (each type's default first; bodies included) |
| POST | `/email-templates/search` | Search by name, type, status, default flag |
| GET | `/email-templates/types` | Each kind of email: placeholders, reminder schedule keys and values, starting subject and body |
| GET | `/email-templates/:resourceId` | Get one |
| POST | `/email-templates` | Create (starts active, not the default) |
| PUT | `/email-templates/:resourceId` | Change name, subject, body, copied addresses, schedule, variants, receipt template or status |
| POST | `/email-templates/:resourceId/set-default` | Make it its type's default |
| DELETE | `/email-templates/:resourceId` | Delete (refused for a type's default) |

### Signature Profiles (E-sign Templates)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/signature-profiles/search` | Search by `resourceId`, `docType`, `name`; whole profiles, paged |
| GET | `/signature-profiles/:resourceId` | Get one |
| POST | `/signature-profiles` | Create (needs `docType`, `name`, `invitationEmail`) |
| PUT | `/signature-profiles/:resourceId` | Update (lists replace; schedules and emails merge) |
| POST | `/signature-profiles/appendices` | Upload a PDF (multipart `file`, at most 8 MB) for `defaultAppendices` |
| POST | `/signature-profiles/:resourceId/set-default` | Make it its document type's default |
| DELETE | `/signature-profiles/:resourceId` | Delete (refused for a document type's default) |

Sending for signature is done in the app, not the API. Wire rules: endpoints-schedules-reports.md section 32.

### Data Transfer (books in from another system)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/data-transfers/files` | Upload one export (multipart `file` or `sourceUrl`; `.xlsx`, `.xls`, `.csv`, 10 MB) |
| POST | `/data-transfers/previews` | Check the exports under a caller-made `previewId`; writes nothing, up to 2 minutes |
| GET | `/data-transfers/previews/:previewId` | Read a stored preview (CHECKING, READY, NOT_READY, FAILED) |
| POST | `/data-transfers` | Start the transfer a READY preview checked (undone with the rollback below) |
| GET | `/data-transfers` | History, newest first, and `inProgress` |
| GET | `/data-transfers/:resourceId` | Status, and once ended its counts, warnings and what each step did |
| POST | `/data-transfers/:resourceId/cancel` | Cancel before anything is written (QUEUED or IN_REVIEW) |
| POST | `/data-transfers/:resourceId/rollback` | Delete what an ended transfer created; the latest transfer goes first |

Admin of the Organization or Accounting module only. Wire rules: endpoints-master-data.md section 33.

### Catalogs
| Method | Path | Description |
|--------|------|-------------|
| POST | `/catalogs` | Create catalog |
| GET | `/catalogs` | List |
| GET | `/catalogs/:resourceId` | Get by ID |
| POST | `/catalogs/search` | Search |
| PUT | `/catalogs/:resourceId` | Update |
| DELETE | `/catalogs/:resourceId` | Delete |

### Reference Data
| Method | Path | Description |
|--------|------|-------------|
| GET | `/account-classifications` | List all account classification types |
| GET | `/withholding-tax-codes` | List withholding tax codes |

### Bookmarks
| Method | Path | Description |
|--------|------|-------------|
| POST | `/organization/bookmarks` | Create bookmark |
| GET | `/organization/bookmarks` | List |
| GET | `/organization/bookmarks/:resourceId` | Get by ID |
| PUT | `/organization/bookmarks/:resourceId` | Update |
| DELETE | `/organization/bookmarks/:resourceId` | Delete |

### Organization Users
| Method | Path | Description |
|--------|------|-------------|
| GET | `/organization-users` | List |
| GET | `/organization-users/:resourceId` | Get by ID |
| PUT | `/organization-users/:resourceId` | Update |
| POST | `/organization-users/search` | Search |
| POST | `/organization-users/invite` | Invite user |
| DELETE | `/organization-users/:resourceId` | Delete |

### Modules
| Method | Path | Description |
|--------|------|-------------|
| GET | `/modules` | List all modules |
| GET | `/modules/:resourceId` | Get module by ID |

---

## Search, Pagination, Dates, Payment Methods

Covered once, elsewhere (the rules and `field-map.md` are in the jaz-api skill):

- **Search filters and sort**: [search-reference.md](./search-reference.md) (request shape, every operator per field type, each endpoint's filter and sort fields) and rules 43 and 50-51.
- **Pagination**: [endpoints.md](./endpoints.md) → "Pagination (All List Endpoints)", including the endpoints whose `offset` is a row offset; rules 38 and 54 for envelope exceptions.
- **Date formats**: `field-map.md` → "Date Format Matrix" and rule 52 (`YYYY-MM-DD` in, epoch milliseconds out).
- **`paymentMethod` values**: rule 116 (all 11).

---

## Limits & Constraints

| Constraint | Value |
|-----------|-------|
| Request timeout | 5 minutes (300s) |
| Body size limit | 11 MB |
| Line items per transaction | 200 max |
| Payments per transaction | 200 max |
| Tags per transaction | 50 max |
| Tag name length | 50 chars |
| CoA bulk upsert batch | 100 max |
| Search results per page | 1000 max |
| Filter `in` array | 100 values max |
| Filter `reg` patterns | 100 max |
| Journal entries | 2-200 per journal |
| Cash journal entries | 1-100 per cash journal |
| Internal notes | 65536 chars max |
| Reference field | 256 chars max |
| Contact emails | 50 max per contact |
| Shipping addresses | 100 max per contact |
| Sort fields | 25 max per query |

---

## Platform Features Affecting API Behavior

These features exist in the Jaz platform and may affect API responses or cause unexpected errors.

### Approvals
- Bills and invoices can be submitted for approval workflow
- Only admin users (AP permission) can approve submitted bills
- API-created transactions with `saveAsDraft: false` bypass approval workflow
- Approve and request-changes are writable via API: `POST /{entity}/:resourceId/approve` + `bulk-approve` (invoices, bills, both credit notes; irreversible) and `request-changes` (endpoints-transactions.md sections 19c, 19d)

### Lock Dates
- Organizations can set a lock date preventing changes before that cutoff
- POST/PUT requests for transactions dated before the lock date will fail
- Check `lockDate` field in `GET /api/v1/organization` response

### Bulk Operations
- Bulk invoice payments: Record payments for multiple invoices at once
- Bulk bill payments: Record payments for multiple bills at once
- Bulk import: Items (max 1000/batch via XLSX), invoices, journals (CSV/XLSX import, not API)

### Bank Integrations
- Aspire and Airwallex direct bank feeds available
- Bank statement import via `POST /api/v1/magic/importBankStatementFromAttachment` (multipart)
- Direct bank feeds may create bank records automatically

### Inventory
- Items can be PRODUCT (inventory-tracked) or SERVICE (non-tracked)
- Inventory items have costing methods: Fixed Cost or Weighted Average Cost (set at creation, cannot change; an items bulk-upsert row that tries fails with `CANNOT_CHANGE_COSTING_METHOD_FOR_INVENTORY_ITEM`)
- Stock can block insufficient deductions (orange quantity field indicator)
- Inventory adjustments have no API write path: `POST /api/v1/inventory/adjustments` and its sibling spellings return 404 (rule 47)

### Capsules (Workspaces)
- Group transactions by project/workspace
- Move transactions between capsules via `POST /api/v1/moveTransactionCapsules`
- Search transactions within capsules

### Quick Fix (Bulk Update): 24 Endpoints

Bulk-update transactions or line items in a single call. Pattern: `POST /api/v1/quick-fix/{entity}` + `POST /api/v1/quick-fix/{entity}/line-items`.

**Documents**: `invoices`, `bills`, `customer-credit-notes`, `supplier-credit-notes` (× 2 = 8)
**Accounting**: `journals`, `cash-entries` (× 2 = 4)
**Schedulers**: `sale-schedules`, `purchase-schedules`, `subscription-schedules`, `journal-schedules` (× 2 = 8)
**Orders**: `sale-orders`, `sale-quotes`, `purchase-orders`, `purchase-requests` (line items only = 4)

Request: `{ resourceIds: [...], attributes: {...} }` (transactions) or `{ lineItemResourceIds: [...], attributes: {...} }` (line items) or `{ schedulerUpdates: [...] }` (scheduler line items).
Response: `{ updated: [...], failed: [{ resourceId, error, errorCode }] }`. HTTP 200 = all succeeded. **207 Multi-Status** = partial failure (check both arrays). 422/500 = total failure (standard error shape).

### Background Jobs

Any operation that returns a `jobId` is tracked here. Statuses, examples and the `resourceId` filter: `endpoints-bulk-edits.md` section 23.

| Method | Path | Description |
|--------|------|-------------|
| GET | `/background-jobs/:resourceId` | One job by its ID (the `jobId` value) |
| POST | `/background-jobs/search` | Search jobs; filter by `resourceId` (the `jobId` value), `status`, `jobType`, `createdAt` |

Known jobTypes: `UPSERT_CONTACTS`, `UPSERT_ITEMS`, `PROCESS_BANK_STATEMENT_FILES`, `MAGIC_TRANSACTION_*`.

### Export Records

| Method | Path | Description |
|--------|------|-------------|
| GET | `/export-records/columns/:entityType` | List exportable columns for an entity type |
| POST | `/export-records/preview` | Preview: returns `totalRecords`, `previewRows`, `resolvedColumns`, `filterDescription` |
| POST | `/export-records` | Generate XLSX export; returns `fileUrl` (pre-signed S3, ~5 min TTL), `fileName`, `totalRecords` |

`outputFormat: "XLSX"` is required. Pass `query` OR `filter`, never both (server enforces). Entity types: INVOICE, BILL, CUSTOMER_CREDIT_NOTE, SUPPLIER_CREDIT_NOTE, SALE_PAYMENT, PURCHASE_PAYMENT, BATCH_PAYMENT, CONTACT, ITEM, CAPSULE, SCHEDULED_TRANSACTION, JOURNAL, BANK_RECORD, CASHFLOW_TRANSACTION, FIXED_ASSET, CHART_OF_ACCOUNT, TAX_PROFILE.

### Jots (Judgment Journal)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/jots` | Batch-record judgment entries (1-100, per-entry acks; a bad entry never fails the batch) |
| POST | `/jots/search` | Search judgment entries. Server-pinned sort: critical and withheld-write first, then newest. `includeStats` adds per-credential disposition counts |
| POST | `/jots/:resourceId/disposition` | Append a review disposition (FLAG / REJECT / ENDORSE), append-only |

See endpoints-transactions.md section 25 for request/response shapes and the `refs` grammar (`TYPE:resourceId[#field][:RELATION]` in `raw`).

---

## Additions since 2026-07-11

Live routes added after the tables above were last regenerated. Unless a subsection names its
wrapper, it has no `clio` subcommand or MCP tool: call it with a raw request.

### Request changes (18): 2026-08-06

`POST /{entity}/:resourceId/request-changes` and `POST /{entity}/bulk-request-changes` for
`invoices`, `bills`, `customer-credit-notes`, `supplier-credit-notes`, `purchase-orders`,
`purchase-requests`, `sale-orders`, `sale-quotes`. Claims uses a different bulk shape:
`POST /claims/:resourceId/request-changes` + `POST /claims/bulk/request-changes`.
Bodies and per-record outcome semantics: endpoints-transactions.md section 19c. Wrapped by
`request_document_changes` / `bulk_request_document_changes` and `clio approvals`.

### Payments, bulk and batch (9): 2026-08-13

| Method | Path | Description |
|--------|------|-------------|
| POST | `/sales/payments/search` | Search sale payments (see SKILL.md Rule 64) |
| POST | `/purchases/payments/search` | Search purchase payments |
| POST | `/sales/bulk-payments` | Record many sale payments |
| POST | `/sales/batch-payments` | Record a sale payment batch |
| POST | `/purchases/bulk-payments` | Record many purchase payments |
| POST | `/purchases/batch-payments` | Record a purchase payment batch |
| POST | `/payments/bulk-delete` | Delete many payments |
| POST | `/batch-payments/search` | Search payment batches |
| POST | `/batch-payments/bulk-delete` | Delete many payment batches |

### Cash entries and transfers, bulk (3): 2026-08-13

| Method | Path | Description |
|--------|------|-------------|
| POST | `/cash-entries/bulk-upsert` | Bulk create/update cash entries |
| POST | `/cash-entries/bulk-delete` | Bulk delete cash entries |
| POST | `/cash-transfers/bulk-upsert` | Bulk create/update cash transfers |

Neither bulk cash route applies the `issueDate`/`date` → `valueDate` aliases their
single-create siblings do; the alias middleware rewrites the top-level body only, and on
these routes the aliased keys sit inside the `cashEntries[]` / `cashTransfers[]` rows. Send
`valueDate` on bulk rows.

### Record-list option pickers (4): NOT WRAPPED

These four exist in the REST API but this client has **no wrapper for them and no
tool exposes them**, so they cannot be called from here. They are listed only so
that looking for them and finding nothing is not mistaken for the catalog being
incomplete. Reaching them needs a raw HTTP call.

| Method | Path | Description |
|--------|------|-------------|
| GET | `/record-lists/:format/options` | Options for a record-list format |
| POST | `/record-lists/:format/resolve` | Resolve a record list |
| GET | `/custom-fields/:resourceId/options` | Options for a custom field |
| GET | `/nano-classifiers/:resourceId/options` | Options for a nano-classifier |

### Bank-record archive (2): 2026-08-15

| Method | Path | Description |
|--------|------|-------------|
| POST | `/bank-records/:accountResourceId/archive` | Archive bank records |
| POST | `/bank-records/:accountResourceId/unarchive` | Unarchive bank records |

### Withholding (2): 2026-07-31, withholding-codes 2026-10-06

| Method | Path | Description |
|--------|------|-------------|
| POST | `/payments/withholding` | Record withholding on a sale / sale credit note payment (see SKILL.md Rule 45) |
| GET | `/withholding-codes` | Withholding codes (BIR ATCs) for line `withholdingTax` and 2307 allocations (Rule 98) |

### Attachments on registers and cash entries (21): 2026-11-19

`GET` and `POST /{type}/:resourceId/attachments`, `DELETE /{type}/:resourceId/attachments/:attachmentResourceId`
for `fixed-assets`, `deferrals`, `leases`, `loans`, `cash-in-entries`, `cash-out-entries`, `cash-transfers`.
Upload takes the `file` field only (no `attachmentType`). Wrapped by `get_attachments` /
`add_attachment` / `delete_attachment` and `clio attachments`.

### Deposit accounts (2): 2026-11-24

| Method | Path | Description |
|--------|------|-------------|
| GET | `/deposit-accounts` | Flagged deposit accounts, one side per call (`depositContactType` required), balances per currency (`list_deposit_accounts`) |
| PUT | `/deposit-accounts` | Flag (`CUSTOMER` / `SUPPLIER` + `restrictPaymentOverdraft`) or unflag (`null`) accounts, 1-500, one change (`flag_deposit_accounts`) |

---

*Last updated: 2026-08-16 (added the "Additions since 2026-07-11" section: request-changes ×18, payments bulk/batch ×9, cash bulk ×3, record-list option pickers ×4, bank-record archive ×2, withholding ×1; dropped the "every endpoint" claim: the tables above cover the endpoints clio wraps, not the whole surface). Previous: 2026-07-11 (added Jots judgment journal: 3 endpoints). 2026-04-29: Added 3 drafts lifecycle endpoints (validate, convert-to-active, submit-for-approval), bulk-friendly, mixed-type batches up to 500. Same day: 8 reconciliation action endpoints; 8 bulk-upsert endpoints. 2026-04-09: Background Jobs, Export Records, contacts bulk-upsert.*

**Regeneration note**: this file is hand-maintained and NOT covered by the drift gate (whose
`docsPaths` lists only `endpoints.md` and its `endpoints-*.md` domain files, and which only reads `### METHOD /api/v1/...` headers).
Nothing catches it going stale. Re-derive it from `spec/openapi.yaml` whenever the spec
refresh lands, and treat the spec as authoritative on any disagreement.
