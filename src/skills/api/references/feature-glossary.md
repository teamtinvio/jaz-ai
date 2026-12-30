# Feature Glossary

Business context for Jaz platform features: what they are, when to use them, and which API endpoints correspond. This supplements the API-focused reference files with product knowledge that helps AI agents understand the *purpose* behind API calls.

For full help center content, see [help.jaz.ai](https://help.jaz.ai) or search it with `clio help-center` (the `search_help_center` tool). For the complete endpoint catalog (80+), see `full-api-surface.md` in the jaz-api-reference skill.

---

## Invoices

Sales documents sent to customers for goods/services rendered. Track Accounts Receivable, support multi-currency with FX gain/loss, and integrate with payments, customer credits, delivery slips, and recurring schedules. Statuses: draft, payment due, overdue, partially paid, fully paid.

Key capabilities: draft/approval workflows, multi-currency (auto-fetch ECB rates or custom org rates), scheduled/recurring invoices with dynamic scheduler strings, delivery slips, sales subscriptions with proration, bulk import (up to 1,000), Quick Fix for bulk field edits, GST/VAT adjustments.

If payment date equals invoice date, it's recorded as a cash transaction (not AR). Transaction fees are deducted from cash received, and a payment `adjustment` shifts the cash leg further (net cash = paymentAmount - feesCharged + feesCollected +/- adjustmentValue) without touching AR. RGL = `(Invoice payment / Transaction Rate) - (Cash received / Payment Rate)`.

**API**: CRUD `GET/POST/PUT/DELETE /invoices`, `POST /invoices/search`, `POST /invoices/:id/payments`, `GET /invoices/:id/payments`, `POST /invoices/:id/credits`, `GET /invoices/:id/download`, `POST/GET/DELETE /invoices/:id/attachments`, `POST /invoices/:id/approve`, `POST /scheduled/invoices` (CRUD), `POST /scheduled/subscriptions` (recurring). Generic payment ops: `GET/PUT/DELETE /payments/:id`. **Starting from a PDF/JPG attachment?** Use `POST /magic/createBusinessTransactionFromAttachment` instead: Jaz Magic handles extraction & autofill (see AI Agents section).

---

## Subscriptions (Recurring Invoices with Proration)

Auto-generates invoices on a recurring schedule (weekly, monthly, quarterly, yearly) with automatic proration for mid-period adjustments. When dates or amounts change, prorated invoices or credit notes are generated for partial periods.

**Key differences from scheduled invoices**: Subscriptions auto-prorate (scheduled invoices don't). But currency, tax, and account details must be the same for all line items and cannot be changed after creation (scheduled invoices allow per-occurrence flexibility).

Use subscriptions for: software licenses, retainer services, SaaS billing, any recurring revenue where proration matters. Use scheduled invoices for fixed-amount recurring invoices where you need to change line items, tax, or currency per occurrence.

**Invoices only**, no bills. `businessTransactionType` must be `"SALE"`.

**API**: CRUD `GET/POST/PUT/DELETE /scheduled/subscriptions`, cancel `POST /scheduled/cancel-subscriptions/:id`, search `POST /scheduled-transaction/search` (cross-entity).

---

## Bills

Purchase documents from suppliers for goods/services received. Track Accounts Payable with multi-currency FX. Bills follow the same lifecycle as invoices but with reversed RGL logic and admin-only approval workflows. Supports withholding tax (WHT) on line items.

Key capabilities: bill receipts (short-form template creating bill + payment together), purchase order PDFs from drafts, scheduled/recurring bills, WHT certificate payments (always credited to WHT Payable account), bulk import.

Transaction fees are added to cash spent (not deducted like invoices), and a payment `adjustment` shifts the cash leg further without touching AP. RGL = `(Cash spent / Payment rate) - (Bill payment / Transaction rate)`.

**API**: CRUD `GET/POST/PUT/DELETE /bills`, `POST /bills/search`, `POST /bills/:id/payments`, `GET /bills/:id/payments`, `POST /bills/:id/credits`, `POST/GET/DELETE /bills/:id/attachments`, `POST /bills/:id/approve`, `POST /scheduled/bills` (CRUD). Generic payment ops: `GET/PUT/DELETE /payments/:id`. **Starting from a PDF/JPG attachment?** Use `POST /magic/createBusinessTransactionFromAttachment` instead: Jaz Magic handles extraction & autofill (see AI Agents section).

---

## Orders (Quotes, Sale Orders, Purchase Requests, Purchase Orders)

Pre-invoice / pre-bill documents. Sales pipeline: **Sale Quote** (estimate/quotation) → **Sale Order** → Invoice. Purchase pipeline: **Purchase Request** (requisition) → **Purchase Order** (PO) → Bill.

Key capabilities: a Sale Order links to its source quote via `saleQuoteResourceId` (and a PO to its request via `purchaseRequestResourceId`); the parent must be **issued** (CREATED/ACTIVE), not a DRAFT: create it with `saveAsDraft:false`, or issue an existing draft in place with the update tool's `isDraftToActive*` flag. Orders made by Jaz Magic start PENDING until the update tool's `isPendingToActive*` flag takes them live. Order updates edit lines by `resourceId` and add any line without one (see orders.md). Quotes/requests advance with **accept** (from the issued state), orders with **confirm**. Fulfillment is tracked on the parent via `orderState` (NOT_ORDERED / PARTIALLY_ORDERED / FULLY_INVOICED for quotes, FULLY_BILLED for requests; it follows the linked orders and their invoices or bills; FULLY_ORDERED was retired in 2026-06). Orders convert to invoices/bills via `convert_sale_order_to_invoice` / `convert_purchase_order_to_bill`, and the reverse link is exposed as create-time fields (see orders.md). Orders have no draft; what delete takes: orders.md.

**API**: per entity (`sale-quotes`, `sale-orders`, `purchase-requests`, `purchase-orders`): CRUD `GET/POST/PUT/DELETE`, `POST /…/search`, `POST /…/:id/{accept|confirm}`, `POST /…/:id/void`, `POST /…/:id/fast-fix`, `POST /…/bulk-{accept|confirm|void|delete}`; orders also `POST /…/line-items/bulk-upsert`. Agent surface: `sale_orders` + `purchase_orders` namespaces (create/get/search/update/transition). See `references/orders.md`.

---

## Customer Credits

Credit notes that reduce amounts owed by customers, issued for returns, discounts, or corrections. Can be applied to invoices (same currency only) or refunded to customers. Statuses: draft, credit available, fully applied.

Active credits only can be applied to invoices. Application has no additional ledger impact (already accounted at creation). Refunds use `refundAmount` + `refundMethod` (NOT `paymentAmount`/`paymentMethod`). Voiding a credit deletes associated refunds and unapplies from invoices.

**API**: CRUD `GET/POST/PUT/DELETE /customer-credit-notes`, `POST /customer-credit-notes/search`, `POST /customer-credit-notes/:id/refunds`, `GET /customer-credit-notes/:id/refunds`, `POST /customer-credit-notes/:id/credits` (apply to invoice), `GET /customer-credit-notes/:id/download`

---

## Supplier Credits

Credit notes that reduce amounts owed to suppliers, issued by suppliers for returns, discounts, or corrections. Can be applied to bills (same currency only) or refunded from suppliers. Same lifecycle as customer credits.

Supports withholding tax on credit line items. Supplier credit note PDFs are NOT available for download (internal records only). Import supports credit notes but NOT refunds.

**API**: CRUD `GET/POST/PUT/DELETE /supplier-credit-notes`, `POST /supplier-credit-notes/search`, `POST /supplier-credit-notes/:id/refunds`, `GET /supplier-credit-notes/:id/refunds`, `POST /supplier-credit-notes/:id/credits` (apply to bill)

---

## Deposits

Track advance payments and prepaid balances. Customer deposits are liabilities (money received before goods/services delivered). Supplier deposits are assets (money paid before goods/services received). Support multi-currency, top-ups, drawdowns, and integration with invoice/bill payment workflows.

Can block payments if deposit balance is insufficient. View all contacts with deposits and filter by balance status. Managed via dedicated deposit accounts in the Chart of Accounts.

**The mechanism**: an account is marked as a deposit account by `depositContactType` on the chart-of-accounts record: `CUSTOMER` (advance received, a liability), `SUPPLIER` (advance paid, an asset), or `NULL` (an ordinary account). The flag is listed with `GET /deposit-accounts?depositContactType=CUSTOMER|SUPPLIER` (balances per currency) and set or cleared with `PUT /deposit-accounts`, which also sets `restrictPaymentOverdraft` (block a payment beyond the contact's deposit balance). It is not on the chart-of-accounts models, so `POST /chart-of-accounts` cannot create a deposit account: create the account, then flag it.

There is no dedicated `/deposits` endpoint (returns 404) and none is planned; a deposit is not a document. Once an account is flagged, a deposit movement is an ordinary transaction against it, carrying the ordinary `businessTransactionType` values (`SALE`, `PURCHASE`, `PAYMENT_SALE`, `PAYMENT_PURCHASE`, `JOURNAL_DIRECT_CASH_IN`, `JOURNAL_DIRECT_CASH_OUT`, `JOURNAL_MANUAL`).

**API**: `POST /journals` / `POST /cash-in-entries` / `POST /cash-out-entries` (top up or draw down, one leg on the flagged account), `POST /invoices/:id/payments` / `POST /bills/:id/payments` (draw the deposit down against a document via `accountResourceId`, with `paymentMethod: OTHER`; BANK_TRANSFER/CASH/CHEQUE force a bank account and 422), `POST /cashflow-transactions/search` (read movements). Authoritative version: SKILL.md Rule 47a.

---

## Journal Entries

Manual accounting entries for non-payment transactions. Three types: Manual Journals (multi-line debit/credit entries), Cash Journals (2-line cash transfers between bank accounts with cross-currency support), and Transfer Journals (year-end trial balance transfers, non-editable).

Manual journals support multi-currency: the entire journal can be in the org's base currency or any enabled foreign currency. Foreign currency journal restrictions: (1) no controlled accounts (AR/AP; use invoices/bills instead), (2) no FX system accounts (Unrealized Gain/Loss/Rounding), (3) bank accounts must match the journal's currency (e.g., USD journal → USD bank only).

Minimum 2 balanced entries required. Cash journals are restricted to exactly 2 lines. Bank/cash/current asset/equity/liability accounts cannot have tax profiles applied. Supports scheduled/recurring journals with dynamic scheduler strings (`{{YEAR}}`, `{{MONTH}}`).

Cash transfer FX logic: currency and exchange rates are derived server-side from bank account currencies; do NOT send `currency` or `exchangeRate` on create. Just provide two different-currency bank accounts with amounts; the server handles FX derivation (4 cases: base-base, FX-base, base-FX, FX-FX). Transfer rate = `Cash-in amount / Cash-out amount`.

**API**: CRUD `GET/POST/PUT/DELETE /journals`, `POST /journals/search`, `POST/GET/DELETE /journals/:id/attachments`, `POST /cash-in-entries`, `POST /cash-out-entries`, `POST /cash-transfers`, `POST /cashflow-transactions/search`, `DELETE /cash-entries/:id`, `POST /scheduled/journals` (CRUD)

---

## Capsules

Containers that group related transactions for complex accounting scenarios. Use cases: prepaid expenses (annual insurance amortization), deferred revenue, accrued expenses, fixed asset acquisitions (CIP), intercompany transactions, renovation projects.

Prepaid expenses and deferred revenue kept on the books belong in the Deferrals register (below); capsules are for items kept manually, and for accruals and the other cases above.

A capsule links invoices, bills, journals, and schedulers into a single logical unit. If a scheduler belongs to a capsule, every recurring entry it generates is automatically created under that same capsule; this is how prepaid expenses, deferred revenue, and accruals spread entries across periods while keeping them grouped. The ledger can be filtered and grouped by capsule (the only enrichment that supports group-by). Capsule Types are customizable labels. A capsule must be empty before deletion. Transactions can be bulk-attached via Quick Fix or moved between capsules.

**API**: CRUD `GET/POST/PUT/DELETE /capsules`, `POST /capsules/search`, `POST /move-transaction-capsules`, CRUD `GET/POST/PUT/DELETE /capsuleTypes`, `POST /capsuleTypes/search` (also available as `/capsule-types/*` kebab-case aliases)

---

## Reports

Financial statements and accounting reports for compliance, analysis, and audit. All reports support multi-currency display, exchange rate transparency, and Excel/PDF export.

| Report | What it shows |
|--------|--------------|
| **Trial Balance** | Debit/credit verification worksheet; if unbalanced, arithmetic error exists |
| **Balance Sheet** | Assets/liabilities/equity snapshot at a point in time |
| **Profit & Loss** | Revenue/costs/expenses over a period; supports tracking tag filters |
| **Cashflow Statement** | Cash inflows/outflows categorized as operating/investing/financing |
| **General Ledger** | Complete record of all transactions; group by accounts/contacts/transactions/relationships/tax profiles/capsules |
| **Aged Receivables** | Outstanding invoices by overdue periods; summary and detail views |
| **Aged Payables** | Outstanding bills by overdue periods; summary and detail views |
| **Cash Balance** | Bank/cash account balances at a specific date |
| **Equity Movement** | Changes in equity accounts over a period |
| **Bank Balance Summary** | Consolidated bank account balances with lock dates and currencies |

FX-related accounts auto-created: FX Bank Revaluation, FX Realized, FX Unrealized, FX Rounding (each with Gains and Loss variants). Retained Earnings auto-updates at financial year-end via CYE rollover.

**API**: `POST /generate-reports/trial-balance`, `POST /generate-reports/balance-sheet`, `POST /generate-reports/profit-and-loss`, `POST /generate-reports/general-ledger`, `POST /generate-reports/cashflow`, `POST /generate-reports/cash-balance`, `POST /generate-reports/ar-report`, `POST /generate-reports/ap-report`, `POST /generate-reports/bank-balance-summary`, `POST /generate-reports/equity-movement`, and more. Data exports: `POST /data-exports/trial-balance`, `POST /data-exports/profit-and-loss`, `POST /data-exports/general-ledger`, etc. Also: `POST /generate-report-packs-pdf`, `POST /statement-of-account-export`

---

## Contacts

Customer and supplier records. A single contact can be both customer AND supplier simultaneously. Each contact has transaction settings (default payment terms, currency, GST profile, WHT codes, PDF/email templates) that auto-fill when creating transactions.

Contact Groups organize contacts for report filtering (Aged Receivables/Payables, Ledger). Contact Relationships use pre-defined types (Associate Company, Director/Shareholder, Parent Company, etc.) for related-party reporting. Sales Activity PDFs show statement of balances and accounts per currency.

**API**: CRUD `GET/POST/PUT/DELETE /contacts`, `POST /contacts/search`, CRUD `GET/POST/PUT/DELETE /contact-groups`, `POST /contact-groups/search`

---

## Products & Items

Items for sales (revenue accounts) and purchases (expense accounts). Each item has Internal Name (org use), Sale Name (invoice PDF), and Purchase Name (bill PDF). Items support default tax profiles, COGS tracking, and unique item codes.

Inventory items use Fixed Cost (non-GAAP, for fully-landed costs) or Weighted Average Cost. Bills and WAC-ticked journal or cash lines move the average; customer credit notes do not. Costing method cannot be changed after selection. "Block insufficient deductions" (on by default) prevents sales reducing stock below zero.

Catalogs group items for bulk application to invoices/credits/scheduled invoices/subscriptions. Catalogs can be assigned to contact groups.

**API**: CRUD `GET/POST/PUT/DELETE /items`, `POST /items/search`, `DELETE /items/:id` (also deletes inventory items), `POST /inventory-items`, `GET /inventory-items`, `GET /inventory-item-balance/:id`, CRUD `GET/POST/PUT/DELETE /catalogs`, `POST /catalogs/search`, `POST /purchase-items/search`

---

## Bank Reconciliations

Match bank statement lines to Jaz transactions to verify cash balances. This is where most day-to-day bookkeeping happens: reconciling what the bank shows vs what Jaz has recorded.

**Auto-Reconciliation**: Runs daily at midnight with configurable rules: Match (existing transactions), Quick Reconcile (create journals), Apply Rule (bank rules), Cash Transfer. Three magic thresholds: Strict, Balanced, Lenient. Can exclude specific records via Saved Search.

**Magic Match**: Auto-suggests transaction matches within 30 days (with contact) or 3 days (payments only), matching by amount + contact name.

**Bank Feeds**: Connect Airwallex, Aspire, Stripe, Wise, or Xendit for automated statement sync (up to 12 months history, daily auto-sync).

**Bank Rules**: Two halves. The WHEN is the inline `searchFilter` condition deciding which statement lines the rule applies to; without one the rule is never suggested under Apply Rule, only applied by hand. The THEN auto-allocates amounts using percentage-only or fixed+percentage splits (max 10 fixed + 10 percentage lines). Support dynamic strings `{{bankReference}}`, `{{bankPayee}}`, `{{bankDescription}}`.

Statement amounts are recorded in the bank account's currency, no auto-conversion. Cross-currency transactions prompt for cash received/spent in statement currency. Reconciled transactions become uneditable (must reset to edit).

**API**: `POST /bank-records/:accountResourceId` (JSON import), `POST /bank-records/:accountResourceId/search`, `POST /magic/importBankStatementFromAttachment` (multipart CSV/OFX), CRUD `GET/POST/PUT/DELETE /bank-rules`, `POST /bank-rules/search`, `GET /bank-accounts`, `POST /search-magic-reconciliation`

---

## Approvals

Workflow for draft invoices and bills requiring admin sign-off before activation. Three user roles: Admins (approve + create active), Preparers (submit drafts for approval), Members (submit own drafts only). Status progression: Draft → For Approval → Approved (active). Approval PDFs capture Submitted By / Approved By audit trail.

**API**: `POST /{invoices|bills|customer-credit-notes|supplier-credit-notes}/:id/approve` and `/bulk-approve` (irreversible: posts the ledger), `POST /{entity}/:id/request-changes` (jaz-api-reference `endpoints-transactions.md` sections 19c, 19d)

---

## Fixed Assets

Fixed asset register with straight-line depreciation. Register assets from invoice/bill line items or standalone. Auto-posts monthly depreciation journal entries. Formula: `(Cost - Salvage Value) / Useful Life`.

Fixed assets lock their linked line items: cannot edit account, amounts, or exchange rates on a line item with an active fixed asset. Must delete the asset before modifying the line item. Fixed asset journals can be grouped in capsules for CIP, renovations, and disposals.

**API**: CRUD `GET/POST/PUT/DELETE /fixed-assets`, `POST /fixed-assets/search`, `POST /mark-as-sold/fixed-assets`, `POST /undo-disposal/fixed-assets/:id`, `POST /discard-fixed-assets/:id`, `POST /transfer-fixed-assets`, `POST /fixed-assets/preview-custom-schedule` and `POST /fixed-assets/calculate-disposal` (both read-only), `POST /fixed-assets-types/search`

---

## Deferrals

Spreads whole bill, invoice or journal lines over months: prepaid expenses (an asset released to expense) and deferred revenue (a liability released to revenue). The amount is never typed: it is the net of tax of the chosen lines, which must come from one document and one account marked as a deferral account. Jaz posts the whole release schedule when the deferral is activated, including every past period if the start date is in the past; it does not create the bill, invoice or journal, which the user records as usual. A draft posts nothing but holds its lines.

Editing a schedule field on an active deferral rewrites every row and is refused once a period is locked. Close out stops the releases and posts nothing for the remaining balance (it stays on the deferral account until the user journals it); reopen undoes it. Deleting a deferral frees its lines. A bill, invoice or journal with a line in a deferral cannot be voided (`CANNOT_VOID_BUSINESS_TRANSACTION_LINKED_WITH_DEFERRAL`), and that line cannot be edited, until the deferral is deleted. Life is 1-1200 months; periods are anniversaries of the start date, not calendar months.

**Tools and reports**: `search_deferral_accounts`, `search_deferral_eligible_lines`, `create_deferral`, `close_out_deferral`, `get_deferral_totals` (always pass the category); `generate_deferrals_summary`, and `generate_deferrals_reconciliation_summary` for register vs ledger.

**API**: `POST /deferrals/eligible-lines/search`, CRUD `/deferrals`, `POST /deferrals/search`, `GET /deferrals/totals`, `POST /close-out/deferrals/:id`, `POST /reopen/deferrals/:id`, `PUT /deferral-accounts`

---

## Leases (IFRS 16)

Lessee leases under IFRS 16 and hire purchase (a lease type, not a loan). The amounts come from the rent schedule and the discount rate, not a typed balance. Jaz posts the recognition entry (right-of-use asset and lease liability), then each month the interest, the depreciation and the current/non-current move. It never posts rent: the user records every rent payment as a bill or cash entry coded to the current lease liability account, not Rent Expense, or the reconciliation shows a gap. A lease from before Jaz starts at the go-live date with the remaining term and rent, and stays out of the opening balances.

A draft posts nothing; activating posts the schedule. Editing a schedule field on an active lease rewrites every entry and is refused once a month is locked; there is no rent review, so a mid-life change is terminate plus a new lease. Close out stops posting but leaves the liability and asset on the books; reopen undoes it. Terminate takes the lease off the books at a month-end with a gain or loss (preview first); undo termination reverses it. The discount rate is % per MONTH (6% a year is 0.5). The term is 1-600 months. A short-term or low-value lease can be registered as EXEMPT and posts nothing.

**Tools and reports**: `create_lease`, `get_lease_schedule`, `get_lease_totals`, `terminate_lease`; `generate_leases_summary`, and `generate_leases_reconciliation_summary` for register vs ledger. The `leases-register` export has a Maturity Analysis sheet.

**API**: CRUD `/leases`, `POST /leases/search`, `GET /leases/totals`, `GET /leases/:id/schedule`, `POST /leases/calculate-flat-rate`, `POST /terminate/leases/:id`, `POST /undo-termination/leases/:id`, `POST /close-out/leases/:id`

---

## Loans

Borrowings, term loans (with a repayment schedule) and on-demand accounts (director, shareholder, related-party or intercompany: no schedule, and no interest posted). The principal and terms are entered; the schedule follows from them. Each month-end Jaz posts the interest and the current/non-current move. It never posts cash: the user records the drawdown receipt (non-current loan account) and every installment in full (current loan account), and no loan event is needed for a scheduled repayment. Revolving credit, foreign-currency loans, loans given and fixed deposits are not in the register.

A draft posts nothing; activating posts the schedule. Editing terms on an active loan rewrites the schedule and is refused once a month is locked; for a mid-life change use a loan event (drawdown, prepay, rate change, payment holiday, capitalize interest, restructure, refinance, settle, forgive, convert to shares). Events go forward only and only the latest can be undone (`undo_loan_event`). Close out stops posting and keeps the balance; reopen undoes it. The rate is % per YEAR (6.5 means 6.5% a year). The term is 1-600 months.

**Tools and reports**: `preview_loan_schedule`, `create_loan`, `get_loan_totals`, the loan event tools; `generate_loans_summary`, `generate_loans_maturity_analysis` (the liquidity note) and `generate_loans_reconciliation_summary` for register vs ledger (a non-zero gap is a missed or mis-coded repayment).

**API**: CRUD `/loans`, `POST /loans/search`, `GET /loans/totals`, `POST /loans/preview-schedule`, `POST /settle/loans/:id` and the other event routes, `POST /undo-event/loans/:id`, `POST /close-out/loans/:id`

---

## AI Agents

**Clio**: AI assistant for accounting tasks. Auto-extracts invoice/bill data from PDF/image attachments (OCR), detects multi-step transactions (prepaid expenses, deferred revenue, accruals), and suggests capsule creation with linked schedulers. Creates draft transactions for user review. Session-based (no persistent chat history). Available on web and Android (iOS coming).

**Email Agent**: Configure your own AI agent in Agent Suite > Email Agent with name, email (a-z, 0-9, + symbol), and workflow preferences.

**Jaz Magic**: The extraction & autofill engine. When users start from an attachment (PDF, JPG, document image), Jaz Magic is the correct path; it handles OCR, line item detection, contact matching, and CoA auto-mapping via ML learning, producing a complete draft transaction. Contact-level settings control extraction behavior: line items (detailed extraction), summary totals (single amount), or none. Up to 10 images can be merged into a single PDF. **Do not manually parse attachments to construct `POST /invoices` or `POST /bills`; always use Jaz Magic when the input is a file.**

**API**: `POST /magic/createBusinessTransactionFromAttachment` (**attachment → draft transaction**, the primary endpoint for file-based creation), `POST /magic/importBankStatementFromAttachment` (bank statements)

---

## Settings & Configuration

**Chart of Accounts**: Account codes, names, types (Revenue, Expense, Asset, Liability, Equity), subtypes, lock dates per account. System accounts (AR, AP, FX) are auto-created and cannot be deleted.

**Tax Profiles**: GST/VAT codes with rates, scoped to sales-only, purchases-only, or both. Pre-provisioned per org; discover via GET, never create.

**Currencies & FX Rates**: Enable currencies before use. Rate priority: transaction-level custom rate > org-level custom rate > ECB/Frankfurter auto-fetch. No org or platform rate for that date: refused (422); send exchangeRate. Rate direction: `rate` = functionalToSource (1 base = X foreign).

**Transaction Data Enrichments** (four optional metadata layers at different granularities):

| Layer | Scope | Purpose | Reporting | PDF | Scheduler |
|-------|-------|---------|-----------|-----|-----------|
| **Tracking Tags** | Transaction only | Hashtags for advanced reporting | Filter | No | Inherited |
| **Nano Classifiers** | Line item; fixed asset, lease, deferral and loan records | Classification intent (department, cost center) | Filter | Yes (line items) | Inherited |
| **Capsules** | Group of transactions | Workflow container for multi-step accounting | Filter + Group by | No | All entries land in capsule |
| **Custom Fields** | Transaction | Additional record-keeping | No impact | Yes | No |

- **Tracking Tags**: Like hashtags on transactions, data enrichment for advanced reporting. Transaction-level only (not line items). Can be set on schedulers; generated entries inherit them. Cannot group by tags in reports, only filter.
- **Nano Classifiers**: Data enrichment with a classification intent: group line items into named classes within a classifier (e.g., Department: Engineering/Sales/Finance). On documents they sit on line items, not transaction headers; fixed assets, leases, deferrals and loans carry them on the record itself. Can be displayed on PDF line items. Can be set on schedulers; generated entries inherit them. Assigning classifiers to items auto-applies them to line items in transactions.
- **Capsules**: Not a classification, a workflow container that groups related transactions for a specific accounting scenario (prepaid, deferred, accrual, CIP). The only enrichment supporting group-by in reports. See dedicated Capsules section above.
- **Custom Fields**: Text/number/date/dropdown fields for additional record-keeping. Transaction-level, applied to invoices/bills/journals/contacts. Can show on PDFs and be made mandatory. No reporting impact, not available on schedulers.

**Lock Dates**: Prevent edits to transactions before a date (org-wide or per-account). Prevents backdated entries.

**User Roles**: Admin (full access), Preparer (create drafts, submit for approval), Member (own drafts only). Granular permissions by module (AR, AP, Treasury, Journals).

**API**: CRUD `GET/POST/PUT/DELETE /chart-of-accounts`, `POST /chart-of-accounts/bulk-upsert`, `POST /chart-of-accounts/search`, `GET /tax-profiles`, `POST /tax-profiles/search`, CRUD `GET/POST/PUT/DELETE /tags`, `POST /tags/search`, CRUD `GET/POST/PUT/DELETE /custom-fields`, `POST /custom-fields/search`, `POST /organization/currencies` (enable), `POST /organization/currencies/:code/rates` (set FX rate, CRUD), `GET /organization` (org details), CRUD `GET/POST/PUT/DELETE /organization/bookmarks`, CRUD `GET/POST/PUT/DELETE /nano-classifiers`, `POST /nano-classifiers/search`, `GET /organization-users`, `POST /organization-users/search`. Reference data: `GET /account-classifications`, `GET /withholding-codes` (withholding ATCs), `GET /withholding-tax-codes` (MSIC/PSIC industry codes), `GET /tax-types`, `GET /modules`

---

## Collaboration

Threaded comments on records for team communication and audit trails: invoices, bills, credit notes, quotes, orders, purchase requests, claims, payruns, journals, cash entries, cash transfers, bank records, fixed assets, deferrals, leases, and loans. Tag team members with @mentions to trigger notifications.

**API**: `GET /collaboration/{entityType}/{resourceId}/threads`, `POST /collaboration/{entityType}/{resourceId}/comments`, `GET /collaboration/notifications`

---

## Data Import

Bulk import for all entity types. All imports use .xlsx templates with error review before finalizing. Limits: 1,000 rows (invoices/bills/journals/credits/items), 2MB (items), 12 files (bank statements). Imports create active transactions (not drafts) for invoices/bills. Items can update existing records based on item code.

Bank statement import supports CSV and PDF with configurable column mapping. Statement amounts recorded in bank account currency (no auto-conversion). Auto-detects date format.

**API**: `POST /magic/importBankStatementFromAttachment` (multipart: `sourceFile`, `accountResourceId`, `businessTransactionType: "BANK_STATEMENT"`, `sourceType: "FILE"`)

### Quick Fix (Bulk Update)

Mass-edit transactions and line items in a single operation. Replaces the need to open and update each transaction individually. Supports all transaction types (invoices, bills, credit notes, journals, cash entries) and their scheduled/subscription variants, plus line items on sale orders, sale quotes, purchase orders and purchase requests. Common use cases: batch date corrections, reassigning contacts, bulk-tagging for reporting, changing accounts/tax profiles across multiple line items.

**API**: `POST /api/v1/quick-fix/{entity}` (transaction-level) + `POST /api/v1/quick-fix/{entity}/line-items` (line-item-level). 24 endpoints total (orders: line items only).

### Ledger Find & Fix

Find and fix, or recode, records across record types in one pass: find invoices, bills, credit notes, journals and cash entries by a condition (reference, date range, contact, current account), preview one change to their contact, date, capsule, tags, account or classifiers, and apply it once the user has checked the preview. Users ask for it as "find & fix", "recode", "reclassify", "retag", "re-date" or "move these to account X". Quick Fix stays for a known set of records of one type and for the fields this does not change.

**API**: `POST /api/v1/ledger/find-fix/transactions/preview` or `POST /api/v1/ledger/find-fix/line-items/preview`, then `POST /api/v1/ledger/find-fix/apply`. See rule 107a.

---

*Maintained alongside [help.jaz.ai](https://help.jaz.ai).*
