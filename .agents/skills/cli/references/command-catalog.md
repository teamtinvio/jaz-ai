# Clio Command Catalog

Complete reference for all 86 command groups. Organized by domain.

---

## Transactions

### `clio invoices`: Sales invoices
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search` | `--reference`, `--contact-name`, `--status`, `--from`, `--to`, `--tag`, `--sale-order-id` (invoices created from that order), `--sort`, `--order` |
| `create` | `--contact`, `--date`, `--due`, `--ref` or `--auto-ref`, `--currency`, `--exchange-rate`, `--lines`, `--finalize`, `--input` |
| `update <id>` | `--date`, `--due`, `--ref`, `--lines`, `--input` |
| `delete <id>` | |
| `pay <id>` | `--amount`, `--transaction-amount`, `--account`, `--method`, `--ref`, `--date` |
| `apply-credits <id>` | `--credit-note`, `--amount` |
| `download <id>` | `--variant DELIVERY_SLIP` for the delivery slip, `--json`: returns the PDF URL; writes no file |
| `draft list` | `--max-rows N`, `--ids`, `--json`: ⚠️ fans out 1 attachment lookup per draft (5 in flight); pass `--max-rows 10` for spot checks |
| `draft finalize <id>` | `--account`, `--input` |
| `bulk-upsert` | `--input <file>`, `--json`: **FLAT** shape, DEPRECATED (one line per row via `itemDescription`+`totalAmount`+`invoiceAccountResourceId`). Async → jobId. `currencyCode` REQUIRED |
| `bulk-upsert-line-items` | `--input <file>`, `--json`: **NESTED** shape (multi-line per row via `lineItems[]`; optional per-row `payment`). Async → jobId. `currencyCode` REQUIRED |

### `clio bills`: Purchase bills
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search` | `--reference`, `--contact-name`, `--status`, `--from`, `--to`, `--tag`, `--purchase-order-id` (bills created from that order), `--sort`, `--order` |
| `create` | `--contact`, `--date`, `--due`, `--ref` or `--auto-ref`, `--currency`, `--exchange-rate`, `--lines`, `--finalize`, `--input` |
| `update <id>` | `--date`, `--due`, `--ref`, `--lines`, `--input` |
| `delete <id>` | |
| `pay <id>` | `--amount`, `--transaction-amount`, `--account`, `--method`, `--ref`, `--date` |
| `apply-credits <id>` | `--credit-note`, `--amount` |
| `draft list` | `--max-rows N`, `--ids`, `--json`: same attachment fan-out warning as invoices |
| `draft finalize <id>` | `--account`, `--input` |
| `bulk-upsert` | `--input <file>`, `--json`: **FLAT** shape, DEPRECATED. Async → jobId. `currencyCode` REQUIRED |
| `bulk-upsert-line-items` | `--input <file>`, `--json`: **NESTED** shape (optional per-row `payment`). Async → jobId. `currencyCode` REQUIRED |

### `clio customer-credit-notes`: Customer credit notes
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search` | `--reference`, `--contact-name`, `--status`, `--from`, `--to`, `--tag`, `--sort`, `--order` |
| `create` | `--contact`, `--date`, `--ref` or `--auto-ref`, `--currency`, `--exchange-rate`, `--lines`, `--finalize`, `--input` |
| `update <id>` | `--date`, `--ref`, `--lines`, `--input` |
| `delete <id>` | |
| `refund <id>` | `--amount`, `--account`, `--method`, `--ref`, `--date` |
| `refunds <id>` | List refunds for a credit note |
| `download <id>` | `--json`: returns the PDF URL; writes no file |
| `draft list` | `--max-rows N`, `--ids`, `--json` |
| `bulk-upsert` | `--input <file>`, `--json`: Nested `lineItems[]`; optional per-row `payment` records a refund. Async → jobId. `currencyCode` REQUIRED |

### `clio supplier-credit-notes`: Supplier credit notes
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search` | `--reference`, `--contact-name`, `--status`, `--from`, `--to`, `--tag`, `--sort`, `--order` |
| `create` | `--contact`, `--date`, `--ref` or `--auto-ref`, `--currency`, `--exchange-rate`, `--lines`, `--finalize`, `--input` |
| `update <id>` | `--date`, `--ref`, `--lines`, `--input` |
| `delete <id>` | |
| `refund <id>` | `--amount`, `--account`, `--method`, `--ref`, `--date` |
| `refunds <id>` | List refunds for a credit note |
| `draft list` | `--max-rows N`, `--ids`, `--json` |
| `bulk-upsert` | `--input <file>`, `--json`: Nested `lineItems[]`; optional per-row `payment` records a refund. Async → jobId. `currencyCode` REQUIRED |

### `clio journals`: Journal entries
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search` | `--reference`, `--from`, `--to`, `--status`, `--tag`, `--type`, `--sort`, `--order` |
| `create` | `--date`, `--ref` or `--auto-ref`, `--entries` (a line may carry `exchangeRate`: account currency to base), `--finalize`, `--input` |
| `update <id>` | `--date`, `--ref`, `--entries`, `--input` |
| `delete <id>` | |
| `transfer-trial-balance` (alias: `ttb`) | `--date`, `--entries`, `--input`, `--currency`, `--exchange-rate`, `--rate-direction` |
| `draft list` | `--max-rows N`, `--ids`, `--json` |
| `bulk-upsert` | `--input <file>`, `--json`: ⚠️ Creates only: a `journalReference` (NOT `reference`) already in use posts a second journal; legs use `journalEntries[]` (NOT `entries[]`); each leg is `organizationAccountResourceId` (NOT `accountResourceId`) + exactly one of `debitAmount`/`creditAmount` (NOT `amount`+`type`), omitting the unused side. No `currencyCode` on journal rows. Async → jobId |

### `clio cash-in`: Direct cash-in entries
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search` | `--ref`, `--from`, `--to`, `--status` |
| `create` | `--account`, `--date`, `--ref` (generated when omitted), `--entries`, `--input` |
| `update <id>` | `--date`, `--ref`, `--entries`, `--input` |
| `delete <id>` | |

### `clio cash-out`: Direct cash-out entries
Same subcommands and flags as `cash-in`.

### `clio cash-transfer`: Cash transfers between accounts
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search` | `--ref`, `--from`, `--to`, `--status` |
| `create` | `--from-account`, `--to-account`, `--amount`, `--date`, `--ref` (generated when omitted), `--input` |
| `delete <id>` | |

### `clio payments`: Payment records
Every `<id>` is a payment record ID (from an invoice or bill paymentRecords, or a credit note refund). A ledger ID from `clio cashflow search` is a different entity and 404s here.

| Subcommand | Key flags |
|------------|-----------|
| `get <id>` | `--json` |
| `download <id>` | `--json`: returns the PDF URL (receipt for an invoice payment, payment advice for a bill payment, refund document for a credit note refund); writes no file |
| `update <id>` | `--date`, `--reference`, `--input` |
| `delete <id>` | |

### `clio cashflow`: Cashflow search
| Subcommand | Key flags |
|------------|-----------|
| `search` | `--from`, `--to`, `--type`, `--direction`, `--ref`, `--sort`, `--order`, `--limit`, `--offset`, `--all` |

---

## Contacts & Configuration

### `clio contacts`: Customers and suppliers
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `search <query>` | `--customer`, `--supplier`, `--status`, `--email`, `--sort`, `--order` |
| `get <id>` | `--json` |
| `create` | `--name`, `--customer`, `--supplier`, `--email`, `--phone`, `--input` |
| `update <id>` | `--name`, `--email`, `--phone`, `--input` |
| `delete <id>` | |
| `bulk-upsert` | `--input <file>`, `--json`: async, returns jobId; poll `clio background-jobs get <jobId>` |

### `clio contact-groups`: Contact grouping
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search <query>` | `--limit`, `--offset` |
| `create` | `--name` |
| `update <id>` | `--name` |
| `delete <id>` | |

### `clio accounts`: Chart of accounts
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `search <query>` | `--sort`, `--order`, `--limit`, `--offset` |
| `get <id>` | `--json` |
| `create` | `--name`, `--code`, `--type`, `--currency`, `--status`, `--input` |
| `delete <id>` | |
| `bulk-upsert` | `--input <file>` (`{ "accounts": [...] }`, max 500), `--allow-earlier-lock-dates`, `--json`: per-row `lockDate` sets the lock, `"clearLockDate": true` removes it, a row with neither keeps it; exit 1 when a lock is not applied or not read back. Sync |
| `deposit-accounts` | `--type CUSTOMER\|SUPPLIER` (required), `--limit`, `--offset`, `--all` |
| `flag-deposit-accounts` | `--account <id...>`, `--type CUSTOMER\|SUPPLIER`, `--restrict-overdraft true\|false` (required to flag), `--unflag`, `--input`: changes org setup |

### `clio items`: Products and services
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search <query>` | `--limit`, `--offset`, `--all` |
| `create` | `--sale-account`, `--purchase-account`, `--sale-tax`, `--purchase-tax`, `--name`, `--sale-name`, `--purchase-name`, `--sale-price`, `--purchase-price`, `--input` |
| `update <id>` | Same as create flags |
| `delete <id>` | |

### `clio tags`: Transaction tags
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search <query>` | `--limit`, `--offset` |
| `create` | `--name`, `--input` |
| `update <id>` | `--name` |
| `delete <id>` | |

### `clio currencies`: Organization currencies
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--format`, `--json` |
| `add <codes...>` | e.g., `clio currencies add EUR GBP` |

### `clio currency-rates`: Exchange rates
| Subcommand | Key flags |
|------------|-----------|
| `list <code>` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `add <code>` | `--rate`, `--rate-direction`, `--from`, `--to` |
| `update <code> <rateId>` | `--rate`, `--rate-direction`, `--from`, `--to` |
| `bulk-upsert` | `--input <file>` (max 500 rates; requires `rateDirection` per rate) |

### `clio tax-profiles`: Tax profiles and tax types
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search <query>` | `--limit`, `--offset` |
| `create` | `--rate`, `--name`, `--tax-type-code` |
| `update <id>` | `--name`, `--rate` |
| `types` | List available tax type codes |
| `withholding-codes` | List withholding codes (BIR ATCs) for a bill line's withholding tax and a Withholding Tax Certificate (2307) |

### `clio filing-submissions`: Tax return filings (read-only, 1 tool)
| Subcommand | Key flags |
|------------|-----------|
| `search` | `--form-type`, `--lifecycle-status`, `--period-year`, `--due-from`, `--due-to`, `--filter` (any other filing filter field, e.g. `{"periodType":{"eq":"QUARTERLY"}}`), `--sort`, `--order`, `--limit`, `--offset`, `--all` |

### `clio custom-fields`: Custom field definitions
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search <query>` | `--limit`, `--offset` |
| `create` | `--name`, `--description`, `--print-on-documents`, `--invoices`, `--bills`, `--customer-credits`, `--supplier-credits`, `--payments`, `--field-format` |
| `update <id>` | `--name` |
| `delete <id>` | |

`--field-format` picks the kind of field: `CUSTOM` (default) is free text; `ALL_CUSTOMERS` / `ALL_SUPPLIERS` / `ALL_CONTACTS` / `ALL_EMPLOYEES` / `ALL_USERS` make it a picklist of that population. The datatype is derived from it, not chosen; there is no NUMBER or DATE field. Send at least one applicability flag or the field appears on nothing.

### `clio catalogs`: Price catalogs
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `search` | `--limit`, `--offset`, `--json` |
| `get <id>` | `--json` |
| `create` | `--name`, `--description`, `--status`, `--input`, `--json` |
| `update <id>` | `--name`, `--description`, `--status`, `--input`, `--json` |
| `delete <id>` | `--json` |

`update` is a FULL REPLACEMENT: pass `--input` with the complete body (get it first), because omitting `items` or `contactGroupResourceIds` drops them. `create` rejects a body with no items.

### `clio bookmarks`: Organization bookmarks
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `create` | `--name`, `--category`, `--value`, `--input` |
| `update <id>` | `--name`, `--value` |

### `clio nano-classifiers`: Tracking categories
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search <query>` | `--limit`, `--offset` |
| `create` | `--type`, `--classes`, `--input` |
| `update <id>` | `--input` |
| `delete <id>` | |

---

## Employee Claims & Settings

### `clio claims`: Employee-expense claims
| Subcommand | Key flags |
|------------|-----------|
| `search` | `--status` (DRAFT, FOR_APPROVAL, PROCESSED, FINALIZED, REJECTED, CANCELLED), `--employee-resource-id`, `--contact-resource-id`, `--reference`, `--from`, `--to`, `--sort`, `--order` |
| `get <id>` | `--json` |
| `create` | `--value-date`*, `--currency`*, `--employee`, `--contact` / `--vendor-name` (XOR), `--items <json>`, `--custom-fields <json>`, `--tags`, `--submit`, `--approval-email` / `--no-approval-email` |
| `update <id>` | its own employee: a DRAFT; a claims Manager or Admin also a FOR_APPROVAL or PROCESSED one, which keeps its status (a PROCESSED one also its profile, approver, currency and rate); partial; `--items` non-empty REPLACES all lines, `--submit`, `--approval-email` / `--no-approval-email` (omitted: no change) |
| `submit` / `approve` / `unpost <id>` | lifecycle (server-enforced transitions) |
| `reject` / `cancel <id>` | `--reason` (1-1000), required |
| `bulk-submit` / `bulk-approve` / `bulk-delete` | `--ids <csv>` (1-500): async, returns jobId |
| `bulk-reject` / `bulk-cancel` | `--ids <csv>`, `--reason`: async, returns jobId |
| `delete <id>` | DRAFT / REJECTED / CANCELLED only |
| `delete-attachment <id> <attId>` | remove one receipt |
| `from-attachment` | `--file` / `--source-url` / `--html` (inline or `@path`): OCR a receipt into a DRAFT claim (async) |
| `preview-conversion` | `--ids`, `--posting-rule`, `--payout-flow` |
| `convert` | `--ids`, `--value-date`*, `--posting-rule`, `--include-payout`, `--payout-date` (on or after `--value-date`), `--payout-reference` (max 255), `--idempotency-key` |
| `record-payout` | `--employee`, `--amount`, `--payment-account`, `--payout-for` (REIMBURSEMENT / ADVANCE) |
| `payouts` | `--employee-resource-id`, `--employee-name`, `--reference`, `--payout-status`, `--payout-type` |
| `tracking-tags` / `custom-field-values` | picker arrays |

### `clio employees`: Claim members
| Subcommand | Key flags |
|------------|-----------|
| `search` | `--name`, `--email`, `--active`, `--claim-profile-resource-id`, `--sort`, `--order` |
| `balances` (alias `search-balances`) | per-employee, per-currency reimbursement owed |
| `get <id>` | `--json` |
| `create` | `--name`*, `--claim-profile`*, `--user` (link login, optional), `--employment-type`, `--email`, `--manager` |
| `update <id>` | `--name`, `--email`, `--phone`, `--manager`, `--claim-profile`, `--employment-type`, `--user` (link/relink), `--archive` / `--activate`, `--clear-email`, `--clear-phone`, `--clear-manager`, `--clear-employment-type`, `--unlink-user` |
| `bind-user <id> <userId>` | bind a login user to an offline employee (no user yet); relink or unlink via `update` |
| `delete <id>` | only if settled (no outstanding balance) |
| `preprocess <fileUrl>` | `--file-type` (CSV / XLS / XLSX): preview rows before import |
| `import` | `--create` / `--update` / `--delete` (JSON arrays): async, returns jobId. A row may carry `payProfileResourceId` + `payFromDate` (`YYYY-MM-DD`); a new Payruns row, or one turning Payruns on for an employee with no pay, needs both; never send one alone. Needs the Employees Admin role (signed-in user or key) |

EmploymentType: `FULL_TIME` · `PART_TIME` · `CONTRACTOR` · `INTERN` · `TEMPORARY` · `CONSULTANT`

### `clio claim-types`: Expense categories (master data)
| Subcommand | Key flags |
|------------|-----------|
| `list` / `get <id>` / `search` | `--limit`, `--offset`, `--all`, `--json` |
| `create` | `--name`, `--expense-account <id>`, `--tax-profile <id>` |
| `update <id>` / `delete <id>` | partial update; default-protected delete |

### `clio claim-profiles`: Per-employee spend policies (master data)
| Subcommand | Key flags |
|------------|-----------|
| `list` / `get <id>` / `search` | `--limit`, `--offset`, `--all`, `--json` |
| `create` | `--name` (+ approval / limit / account options), `--approval-email` / `--no-approval-email` (omitted: off) |
| `update <id>` / `delete <id>` | partial update (`--approval-email` / `--no-approval-email`; omitted: no change); cannot delete the org default |

### `clio posting-rules`: Claim→journal grouping (master data)
| Subcommand | Key flags |
|------------|-----------|
| `list` / `get <id>` / `search` | `--limit`, `--offset`, `--all`, `--json` |
| `create` | `--name`, `--outer-axis`, `--inner-axis`, `--line-template`, `--journal-reference-template`, `--default-bank-account`, `--default` |
| `update <id>` / `delete <id>` | partial update; cannot delete the org default |

`*` = required.

---

## Bank & Reconciliation

### `clio bank`: Bank accounts and records
| Subcommand | Key flags |
|------------|-----------|
| `accounts` | `--limit`, `--json` |
| `get <id>` | `--json` |
| `records <accountId>` | `--from`, `--to`, `--status`, `--description`, `--limit`, `--offset`, `--all` |
| `add-records <accountId>` | `--records`, (JSON array of bank records) |
| `import <accountId> <file>` | `--file`, `--account`, Supports CSV, OFX, XLS, XLSX |
| `auto-recon` | `--type`, `--entries`, READ-ONLY reconciliation suggestions. `--type <workflow>` and `--entries <id,...>` are both REQUIRED (per-entry; no account-wide mode). `--account` optional. |

### `clio bank-rules`: Bank reconciliation rules
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json`. Prints the rule's condition, or says it has none |
| `search <query>` | `--limit`, `--offset`, `--account` |
| `create` | `--name`, `--account`, `--config`, `--search-filter <json>`, `--input` |
| `update <id>` | `--account` (required), `--name`, `--config`, `--search-filter <json>`, `--clear-search-filter`, `--input` |
| `delete <id>` | |

Dynamic strings in rules: `{{bankReference}}`, `{{bankPayee}}`, `{{bankDescription}}`

**A rule without a condition is never suggested.** `--search-filter` is the rule's WHEN side; auto-reconciliation only considers rules whose stored condition is non-null, so a rule created without one exists, lists and applies by hand but is never offered. On `update` the condition is the one field a full-replacement PUT need not resend: **omit `--search-filter` and the stored condition is kept**, pass `--clear-search-filter` to remove it. Shape: `{"version":1,"raw":"description:grab","parsed":{"description":{"contains":"grab"}}}`; `raw` may be blank.

---

## Fixed Assets & Inventory

### `clio fixed-assets` (alias: `fa`): Fixed asset management
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search <query>` | `--limit`, `--offset` |
| `create` | `--amount`, `--name`, `--type`, `--date`, `--input` |
| `update <id>` | `--name`, `--input` |
| `delete <id>` | |
| `discard <id>` | `--disposal-date`, `--gain-loss-account` |
| `sell <id>` | `--id`, `--depreciation-end-date`, `--sale-type`, `--gain-loss-account` |
| `transfer <id>` | `--date`, `--type` |
| `undo-disposal <id>` | Reverse a discard or sale |
| `preview-schedule` | `--input <file>`: check a custom depreciation schedule (read-only; save only when FULLY_SCHEDULED with no errors) |
| `calculate-disposal <id>` | `--depreciation-end-date`: accumulated depreciation at disposal (read-only; run before `sell` or `discard`) |
| `bulk-upsert` | `--input <file>`, `--json`: ⚠️ Date field is `valueDate` (NOT `purchaseDate`: that's the GET response field; bulk request uses `valueDate`). `cost`/`purchaseAmount` synonyms accepted. `effectiveLife`/`usefulLifeMonths` synonyms accepted. Required: `reference`, `registrationType` ("NEW" or "TRANSFER"). Async → jobId |

### `clio leases`: IFRS 16 leases and hire purchase
The register never posts rent: rent bills and payments are coded to the current lease liability account. `--discount-rate` is % per MONTH (6% a year is 0.5).

| Subcommand | Key flags |
|------------|-----------|
| `get <id>` | `--json` |
| `search` | `--name`, `--ref`, `--status`, `--type-code`, `--view-status`, `--end-date` (as-at), `--from`, `--to`, `--limit`. No natural-language search. |
| `create` | `--reference`, `--name`, `--type`, `--start`, `--term`, `--rent`, `--payment-timing`, `--discount-rate`, account flags, `--exempt`, `--finalize`, `--input` (stepped rent, prepaid rent, restoration, ownership). A draft unless `--finalize`. |
| `update <id>` | `--reference`, `--name`, `--notes`, `--activate`, `--input`. A schedule change on an ACTIVE lease rewrites every entry from the start date. |
| `delete <id>` | Removes every posted entry |
| `close-out <id>` | `--date`: stops posting, liability and right-of-use asset stay on the books |
| `reopen <id>` | Undo a close-out |
| `calculate-termination <id>` | `--date`: preview of the gain or loss (positive = gain) |
| `terminate <id>` | `--date`, `--gain-loss-account`: takes the lease off the books |
| `undo-termination <id>` | Undo a termination |
| `totals` | `--end-date`: liability (current and non-current) and right-of-use net book value |
| `schedule <id>` | `--view-date` |
| `types` | Lease types (`typeCode`) |
| `preview-rent` | `--input <file>`: checks rent ranges, saves nothing |
| `flat-rate` | `--rate`, `--financed`, `--term`, `--payment-timing`: hire purchase flat rate to monthly discount rate |
| `bulk-update` | `--input <file>`: partial rows, each needs `resourceId` and `reference`. Async → jobId |
### `clio pay-types`: pay types (what a payslip pays or deducts)
Updates are partial; a `--clear-...` flag empties a field. No natural-language search.

| Subcommand | Key flags |
|------------|-----------|
| `get <id>` | `--json` |
| `search` | `--name`, `--code`, `--category`, `--status`, `--debit-account-resource-id`, `--credit-account-resource-id`, `--limit`, `--offset`, `--sort`, `--order` |
| `create` | `--name`, `--category` (EARNING, OVERTIME, ALLOWANCE, ADDITIONAL_PAYMENT, DEDUCTION, EMPLOYEE_CONTRIBUTION, EMPLOYEE_TAX, EMPLOYER_CONTRIBUTION, EMPLOYER_TAX), `--debit-account` or `--credit-account` by category, `--code`, `--description`, `--status`, `--input` |
| `update <id>` | the same flags, `--clear-code`, `--clear-description`, `--clear-debit-account`, `--clear-credit-account`. The category locks once a payslip uses the pay type |
| `delete <id>` | Refused while anything uses it: set `--status INACTIVE` with `update` |

### `clio payrun-posting-rules`: how a payrun books its journal (not `clio posting-rules`, which is claims)
| Subcommand | Key flags |
|------------|-----------|
| `get <id>` | `--json` |
| `search` | `--name`, `--is-default`, `--inner-axis`, `--journal-date-policy`, `--net-pay-account-resource-id`, `--limit`, `--offset`, `--sort`, `--order` |
| `create` | `--name`, `--net-pay-account`, `--inner-axis`, `--journal-date-policy`, `--payout-batch-type`, `--reference-template`, `--line-template`, `--default`, `--input` |
| `update <id>` | the same flags; `--default` moves the default, which cannot be unset or deleted |
| `delete <id>` | Refused for the default rule only; runs posted with it keep their journals |

### `clio pay-profiles`: shared pay templates
| Subcommand | Key flags |
|------------|-----------|
| `get <id>` | `--json` |
| `search` | `--name`, `--pay-frequency`, `--currency-code`, `--status`, `--limit`, `--offset`, `--sort`, `--order` |
| `create` | `--name`, `--frequency`, `--currency`, `--line <payTypeId[=amount]>` (repeat; no amount means set per employee), `--proration`, `--work-week`, `--days-per-month`, `--description`, `--status`, `--input`. No posting rule: it is chosen at `payruns finalize` |
| `update <id>` | the same flags, `--clear-description`. `--line` replaces every line; frequency and currency lock once employees are on it |
| `delete <id>` | Refused once any employee is or was on it: set `--status INACTIVE` with `update` |

### `clio employee-pay-details`: an employee's pay on a pay profile from a date
A raise is a new pay detail from the new date (the previous one ends the day before), not an update. No `get` or `delete`: read through `search`.

| Subcommand | Key flags |
|------------|-----------|
| `search` | `--employee`, `--pay-profile`, `--in-force-on <date>` (one per employee), `--limit`, `--offset`, `--sort`, `--order` |
| `create` | `--employee`, `--pay-profile`, `--from <date>`, `--figure <payTypeId=amount>` (repeat), `--notes`, `--input` |
| `bulk-create` | `--input <file>` `{ "employeePayDetails": [...] }` (max 500). Rows save separately; refused rows are listed and the exit code is 1 |
| `update <id>` | `--from`, `--to` (last day, ends the pay), `--figure` (replaces every figure), `--notes`, `--clear-to`, `--clear-notes`. Dates: the latest pay detail only |

### `clio payruns`: employee pay runs (one run per period, frequency and currency)
A run goes DRAFT, `approve` (PROCESSED, locked), `finalize` (posted). A draft may first be `submit`ted (FOR_APPROVAL, locked) for a manager to approve, send back (`request-changes`: a draft again) or `reject`; `cancel` ends a draft or a run waiting. Rejected and cancelled runs are final and post nothing. Only a draft changes: a PROCESSED or FINALIZED run takes only its payslip template (`PAYRUN_NOT_DRAFT`). A Payruns Preparer sees, edits, submits and cancels only their own runs. Type and currency cannot change after create; a frequency is set once. Updates are partial; a `--clear-...` flag empties a field. No natural-language search. Period, `employeeCount` and `totalNetPayAmount` filters go through `--filter <json>`.

| Subcommand | Key flags |
|------------|-----------|
| `get <id>` | `--json` |
| `search` | `--name`, `--ref`, `--status`, `--payrun-type`, `--payout-status`, `--pay-frequency`, `--currency-code`, `--payment-from`, `--payment-to`, `--payslip <json>` (`{"employeeResourceId":"...","payoutStatus":["UNPAID"]}`, beside the filters), `--filter <json>`, `--limit`, `--offset`, `--sort`, `--order` |
| `create` | `--currency` and `--ref` (both required; `clio references next --type PAYRUN` gives the next number), `--name`, `--type` (REGULAR, OFF_CYCLE), `--frequency`, `--from`, `--to`, `--payment-date`, `--populate`, `--template`, `--notes`, `--custom-fields`, `--idempotency-key` (default generated), `--input` |
| `update <id>` | `--name`, `--frequency` (a draft that has none), `--from`, `--to`, `--payment-date`, `--ref`, `--template`, `--notes`, `--void-reason` (a VOID run, sent alone), `--clear-notes`, `--clear-template`. A run keeps its reference: `--ref` changes it, a blank one is refused. A new period rebuilds the payslips; any it could not are listed with the reason |
| `delete <id>` | A DRAFT, REJECTED, CANCELLED or VOID run; a FOR_APPROVAL run is cancelled first, a PROCESSED run voided first, a FINALIZED one unposted, then voided |
| `bulk-delete` | `--ids <list>`; a 202 job, poll with `clio background-jobs get <jobId>` |
| `add-employees <id>`, `remove-employees <id>` | `--employees <list>`. An employee with no pay gets an empty payslip, and so does each one added to an OFF_CYCLE run: give it lines with `save-lines`, or fill it from pay with `payslips refresh` |
| `save-lines <id>` | `--payslip <id>` with repeated `--line <payTypeId=amount>` (they REPLACE the payslip's lines), `--notes`, `--clear-notes`; several payslips or kept lines: `--input` `{ "payslips": [...] }` |
| `populate <id>` | Fills from pay profiles; existing payslips are not changed. Lists who was added and skipped |
| `preview-populate <id>` | The same, saving nothing |
| `submit <id>` | DRAFT to FOR_APPROVAL (locked) for a manager; refused with the first problem's code, as `approve` is. A run already waiting is unchanged |
| `bulk-submit` | `--ids <list>` (a repeat is sent once); a 202 job |
| `approve <id>` | DRAFT or FOR_APPROVAL to PROCESSED (locked); an approved run is unchanged. Refused with the first problem's code |
| `bulk-approve` | `--ids <list>` (a repeat is sent once); a 202 job, poll with `clio background-jobs get <jobId>` |
| `request-changes <id>` | `--message <text>` (required, up to 1,000). Sends a FOR_APPROVAL run back: a DRAFT again, with changes requested |
| `bulk-request-changes` | `--ids <list>`, `--message <text>` (one message for all); a 202 job |
| `reject <id>` | `--reason <text>` (optional, up to 1,000). Rejects a FOR_APPROVAL run for good |
| `bulk-reject` | `--ids <list>`, `--reason <text>` (optional, one reason for all); a 202 job |
| `cancel <id>` | `--reason <text>` (required, up to 1,000). Cancels a DRAFT or FOR_APPROVAL run for good |
| `bulk-cancel` | `--ids <list>`, `--reason <text>` (required, one reason for all); a 202 job |
| `validate <id>` | `--journal-date`, `--posting-rule`. Check an approved run as finalize would; saves nothing. Problems print as a list |
| `preview-journal <id>` | `--journal-date`, `--posting-rule`. The journal finalize would post: its lines, totals, date and the posting rule it used, with the same problems; saves nothing |
| `finalize <id>` | `--journal-date`, `--posting-rule` (default: the organization's default rule). Posts the journal of an approved run; a finalized run is unchanged. Preview-journal first, then pass the rule and date it printed (`--posting-rule`, `--journal-date`) |
| `bulk-finalize` | `--ids <list>` (`--journal-date`, `--posting-rule`, or `--input` with a date and rule per run); a 202 job, poll with `clio background-jobs get <jobId>` |
| `unpost <id>` | Back to PROCESSED, still locked. Refused while a payout is live: void it first. A wrong amount: unpost, void, then a new run |
| `void <id>` | `--reason <text>` (required). Cancels an approved run for good; a FINALIZED run is unposted first, a draft is refused: delete it |
| `preview-payouts <id>` | `--account <id>` (bank or cash, run currency), `--value-date`, `--ref`, `--notes`, repeated `--payslip <id[=amount]>` (none: every payslip owed, in full). Saves nothing and moves no money |
| `record-payouts <id>` | The same flags plus `--hash` (retry key, generated if omitted). Records money paid OUTSIDE Jaz and moves none; always a record, never a gateway payment. A 202 job. The same `--hash` and flags return its earlier job, running or finished; without `--hash` a new one is made, a new payout. Only a failed job that paid no one frees its hash |
| `void-payout <journalId>` | `--reason <text>` (required). Voids and deletes the payout's journal; the payslip owes it again (a batch payout reopens every payslip on it). The journal id is in the run's `payouts` (`payruns get`) |

### `clio payslips`: payslips of payruns
| Subcommand | Key flags |
|------------|-----------|
| `get <id>` | Lines, amounts and the PDF link (`generatedDocuments`) |
| `search` | `--payrun`, `--employee`, `--employee-name`, `--pay-profile`, `--payout-status`, `--payrun-status`, `--limit`, `--offset`, `--sort`, `--order` |
| `refresh <id>` | Rebuild one draft payslip from current pay; a pay-setup line replaces every line of its pay type, lines of other pay types stay |
| `refresh-payrun <payrunId>` | `--payslips <list>` (default all). Payslips that cannot be refreshed are listed and the exit code is 1 |
| `generate <payrunId>` | `--payslips <list>` (default all). Makes the PDFs of a finalized run again; a 202 job |

### `clio loans`: Loans (borrowings), term and on demand
The register never posts cash: record the drawdown and every installment yourself. `--rate` and `annualInterestRate` are percent per YEAR. Events go forward only and only the latest can be undone; `--preview` calculates and saves nothing.

| Subcommand | Key flags |
|------------|-----------|
| `search` | `--name`, `--ref`, `--status`, `--kind`, `--type-code`, `--view-status`, `--end-date`, `--limit`, `--all` (no free-text query) |
| `types` | `--type-name`, `--type-code` |
| `get <id>` | `--json` |
| `schedule <id>` | `--view-date` |
| `events <id>` | `--limit`, `--offset`, `--all`, `--max-rows` |
| `ledger <id>` | `--end-date`, `--limit`, `--offset` |
| `totals` | `--end-date`: what we owe, current and non-current |
| `preview-schedule` | `--input <file>`: schedule from terms, saves nothing |
| `create` | `--input <file>`, `--activate` (draft by default) |
| `update <id>` | `--name`, `--notes`, `--activate`, `--input` |
| `delete <id>` / `reopen <id>` | |
| `close-out <id>` | `--date`: stop posting from a month-end (not an exit) |
| `opening-balance <id>` | `--event-type`, `--date`: suggested balance to pass on an event after a missed payment |
| `drawdown <id>` | `--date`, `--amount`, `--keep`, `--opening-balance`, `--preview` |
| `prepay <id>` | `--date`, `--amount`, `--keep` (required), `--preview` |
| `change-rate <id>` | `--date`, `--rate`, `--keep` (required), `--preview` |
| `capitalize <id>` / `payment-holiday <id>` / `restructure <id>` | `--date` or `--from-period --to-period --treatment`, `--preview` |
| `settle <id>` | `--date`, `--penalty`, `--preview` (the payoff) |
| `forgive <id>` / `convert <id>` | `--date`, `--amount` / `--fair-value --share-capital-account`, `--preview` |
| `refinance <id>` | `--input` (refinanceDate + newLoan), `--date` |
| `reclassify-current <id>` | `--date`, `--waiver-date` |
| `undo <id>` | `--event`: reverse the latest event |
| `bulk-upsert` / `bulk-update` | `--input <file>`: max 500, async → jobId |

### `clio reconciliations` (alias: `recon`): Bank reconciliation actions (13 subcommands)
2 async + 11 sync. Each sync call is sent once: after a lost answer, read the entries (`clio bank records --status`) before running it again.

| Subcommand | Type | Key flags |
|------------|------|-----------|
| `quick-reconcile` | async | `--input <file>`: bulk match BSEs to journals (max 500) |
| `bank-rule` | async | `--input <file>`: apply bank rule action to BSEs (max 500) |
| `direct-cash-entry` | sync | `--input <file>`: single cash-in/out line; direction inferred from BSE sign |
| `cash-journal` | sync | `--input <file>`: multi-line cashflow journal (max 200 lines) |
| `manual-journal` | sync | `--input <file>`: ⚠️ caller provides ONLY offset side; Jaz adds the bank-side leg. Sending both → 422 unbalanced |
| `cash-transfer` | sync | `--input <file>`: inter-account transfer; `accountResourceId` is counterparty |
| `invoice-receipt` | sync | `--input <file>`: ⚠️ requires BSE from `bank import` (BANK_STATEMENT_ENTRY type). `bank add-records` BSEs (BANK_RECORD type) → 422 "Invalid business transaction type" |
| `bill-receipt` | sync | `--input <file>`: same BSE-type warning as invoice-receipt |
| `with-payments` | sync | `--input <file>`: ONE BSE against EXISTING open bills/invoices (creates the payment) and/or existing payments |
| `match-to-transaction` | sync | `--input <file>`: 1-100 BSEs (same account, same direction) against ONE open invoice, bill or credit note; one payment per BSE, all or nothing |
| `learned-prediction` | sync | `--input <file>`: accept a learned-prediction suggestion (payload verbatim from `bank auto-recon`) |
| `magic-match` | sync, bulk | `--input <file>`: accept magic suggestions (max 500); a partial success exits 1 |
| `undo` | sync, bulk | `--input <file>`: unlink BSEs; the matched record stays and its id is printed |

### `clio drafts`: Server-side draft lifecycle (3 tools)
Bulk-friendly: one call accepts mixed btTypes (max 500). NOT idempotent on already-promoted drafts (422).

| Subcommand | Type | Key flags |
|------------|------|-----------|
| `validate` | sync | `--input <file>`: pre-flight; returns per-item errors. Idempotent. |
| `convert-to-active` | async | `--input <file>`: promote DRAFT → ACTIVE. Async → jobId |
| `submit-for-approval` | async | `--input <file>`: route into approval workflow. Async → jobId |

Body shape (all 3): `{ items: [{ btResourceId, btType }] }` with `btType ∈ {SALE | PURCHASE | SALE_CREDIT_NOTE | PURCHASE_CREDIT_NOTE}`.

### `clio approvals`: Approve, or send back for changes (4 tools)
The other end of `drafts submit-for-approval`. Approving POSTS THE LEDGER and is one-shot; there is nothing to undo.

| Subcommand | Type | Key flags |
|------------|------|-----------|
| `approve <id>` | sync | `-e/--entity`: invoices, bills, customer-credit-notes, supplier-credit-notes |
| `bulk-approve` | async | `-e/--entity`, `--ids a,b,c` (1-100, no duplicates). Async → jobId |
| `request-changes <id>` | sync | `-e/--entity` (wider set), `-m/--message` REQUIRED: opens the thread, only record of the reason |
| `bulk-request-changes` | async | `-e/--entity`, `--ids` (1-500), `-m/--message`. Async → jobId |

`request-changes` accepts more families than `approve`: also `purchase-orders`, `purchase-requests`, `sale-orders`, `sale-quotes`, `claims`.

**Exit codes carry the outcome, because a refusal is not always an error.** Credit notes refuse with HTTP 200, `isSuccess:false`, and an `approvalStatus` that still reads `APPROVED` (the document's state, not the call's). `0` = approved · `1` = refused, UNCONFIRMED, **or your input was rejected before anything was sent** · `2` = API error. Never read HTTP 200 or `approvalStatus` as success.

Exit 1 carries three meanings here, so **read the JSON, not the number**: a refusal or UNCONFIRMED writes an outcome to **stdout** (`{"approved": false}` / `null`), while a rejected input writes `{"error":{"code":"VALIDATION_ERROR"}}` to **stderr** and nothing to stdout. Only the first two mean the request reached the API.

Claims approve via `clio claims approve` (a different endpoint), not through this group.

### `clio comments`: Comment threads on records (6 tools)
Every subcommand takes the record's id and `-t/--type`: bills, invoices, supplier-credit-notes, customer-credit-notes, bank-records, sale-quotes, sale-orders, purchase-requests, purchase-orders, claims, payruns, fixed-assets, deferrals, leases, loans, journals, cash-in-entries, cash-out-entries, cash-transfers. `bank-records` also needs `--bank-account <id>`. Cash entries and transfers take the `parentEntityResourceId`.

| Subcommand | Key flags |
|------------|-----------|
| `list <recordId>` | `--limit`, `--offset`, `--comment-limit` (0-50), `--json` |
| `read <recordId>` | `--thread` REQUIRED, `--limit`, `--offset`, `--format`, `--json`. Newest first |
| `add <recordId>` | `--text` REQUIRED, `--thread`, `--json`. Posted under your own name, once: after a lost answer run `list` before sending it again |
| `update <recordId>` | `--thread`, `--comment`, `--text` REQUIRED. Your own comments only |
| `delete <recordId>` | `--thread`, `--comment` REQUIRED. Your own comments only |
| `resolve <recordId>` | `--thread` REQUIRED. A resolved thread takes no new comments |

Mention a teammate with `<@userResourceId>` in `--text` (the `userResourceId` from `clio org-users search --json`). In a shell, put the text in single quotes.

### `clio notifications`: Your comments and mentions (3 tools)
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--status` (unread, the default, or all), `--limit`, `--offset`, `--format`, `--json` |
| `read <notificationId>` | `--json` |
| `unread <notificationId>` | `--json` |
| `read-all` | `--json`. Up to 2000 per run |

### `clio purchase-items`: Purchase-side catalog (read-only, 3 tools)
What the organization can be billed for. No create/update/delete; maintain via `clio items`.

| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--max-rows` |
| `get <resourceId>` | none |
| `search` | `--name`, `--reference`, `--currency-code`: all EXACT plain-string matches |

No free-text `--query`: the endpoint rejects it (`The query field is not supported for this entity`). Filters here are **plain strings, not expression objects**: `PurchaseItemFilter` declares them as bare `string`, so there is no `contains`. `purchaseResourceId` and `resourceId` also exist and are reachable via `--filter`.

### `clio navigate` (alias: `nav`): Dashboard deep links (offline, 1 tool)
```
clio navigate                                    # discover: all destinations, capped
clio navigate --query invoice --kind modal      # discover: narrow the search
clio navigate reports.profit-and-loss            # build: a screen link
clio navigate sales.modal.view-sale --resource-id <id>   # build: focus one record
clio navigate reports.profit-and-loss --org-id <orgResourceId>
```
**Offline**: no API key, no request. The route manifest is generated in the dashboard and committed here.

Omit the destination to SEARCH; give one to BUILD a link. Discovery caps its output and reports the true total, so narrow with `--query`, `--resource` or `--kind` when it says it truncated.

The `--query` search bridges accounting vocabulary to dashboard vocabulary: `invoice` finds the `sale` destinations, `bill` finds `purchase`, `credit note` finds `credit`, `customer` and `supplier` find `contact`, `p&l` finds `profit and loss`. Without that, the word an accountant would type returns nothing.

`--resource-id` attaches a record and is valid only on a record-modal destination (`<resource>.modal.view-*`), or with `--query` to find that record's view; a screen rejects it rather than silently dropping it. Discovery is ranked best match first, and its `--json` carries the best results' links (`url`), as the `navigate` tool does. An unknown key comes back with near-matches.

The URL is the only thing on stdout (the label goes to stderr), so `clio nav <key> | pbcopy` copies a link and nothing else. Links carry no `&org=` unless you pass `--org-id`; without it the link opens in whichever organization the reader is already viewing.

### `clio modules`: Which features are enabled for the organization (read-only, 2 tools)
Provisioned by Jaz; no create/update/delete exists.

| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--max-rows` |
| `get <resourceId>` | none |

`roleCodes` is the column that matters: a module can be enabled and still deny the caller, because access is per role. "The module is on" and "I can use it" are different questions.

### `clio report-templates`: Report layouts and report packs (9 tools)
The saved layout of each report (title, fonts, rows, columns, period), one default per report type, and packs that bundle several reports into one document. Every command that takes `<template>` accepts its resourceId or exact name. Full reference: the api skill's `references/report-templates.md`.

| Subcommand | Key flags |
|------------|-----------|
| `list` | `--json`, `--format`: **no paging flags, deliberately** (the endpoint returns everything) |
| `get <template>` | `--keys a,b` (part of the layout), `--row <id>` (one row), `--config-out <file>` (the whole layout, to edit; not with `--keys`/`--row`), `--json` |
| `search` | `--name`, `--type`, `--category`, `--default`, `--filter`, `--sort`, `--order`: **no paging flags** |
| `default-config` | `--type <T>` (required), `--framework IAS_1\|IFRS_18`, `--out <file>` |
| `create` | `--name`, `--type` (required); `--framework`; layout flags below; `--report <template>` (repeat, packs) |
| `update <template>` | `--name`; layout flags below; `--report <template>` (repeat: replaces a pack's reports) |
| `set-default <template>` | Makes it the default for every export and dashboard view of that report; prints the undo |
| `delete <template>` | Refused for a type's default and a pack's last report |
| `download-pack [pack]` | Renders a pack (default: the default pack) as one PDF, or a Word document with `--output-format DOCX`, and prints a 30-minute link; `--start-date`, `--end-date` (default: the pack's saved period). Can take minutes; a section that cannot be produced refuses the whole pack |

Layout flags on `create` / `update`:
- `--set path=value`: change one value; the value is read as JSON when it parses, else as text (repeatable).
- `--remove path`: remove one value (repeatable).
- `--edits <file>`: a JSON list of edits (`set`, `insert`, `remove`, `updateRow`, `addRow`, `removeRow`, `moveRow`).
- `--config-file <file>`: the whole layout.

```bash
clio report-templates get "Board P&L" --config-out pl.json                 # the whole layout, to a file
clio report-templates create --name "Board P&L" --type PROFIT_AND_LOSS --set pdfTitleConfigs.title="Board P&L"
clio report-templates update "Board P&L" --set colorTheme=calm
clio report-templates create --name "Board pack" --type REPORT_PACK --report "Board P&L" --report "Standard Balance Sheet"
clio exports download --type profit-and-loss --format PDF --start-date 2026-01-01 --end-date 2026-06-30 --template "Board P&L"
clio report-templates download-pack "Board pack" --start-date 2026-10-01 --end-date 2026-10-31
clio report-templates set-default "Board P&L"
```

`list` and `search` return summaries without layouts (`configurationChars` gives each layout's size); `get` returns the layout as an object without the server-owned `coaSnapshot`. Search runs over the full list, so every filter works, `--name` included (the API's own search refuses `and` / `or` and sorting by name). A write prints what the server did not keep, if anything (`notSaved`): profit-and-loss and balance-sheet layouts drop keys the server does not model.

### `clio pdf-templates`: Print layouts of documents (8 tools)
The PDF layout of each document type (invoice, credit note, receipt, refund, statement, quote, purchase order, delivery slips, sale order, cash in / out, bill payment advice, payment request, payslip), one default per type. Every command that takes `<template>` accepts its resourceId or exact name (`--type` narrows a name several types use). Full reference: the api skill's `references/pdf-templates.md`.

| Subcommand | Key flags |
|------------|-----------|
| `list` | `--type <T>`, `--json`, `--format` |
| `search` | `--name`, `--type`, `--default`, `--style`, `--page-order`, `--filter`, `--sort`, `--limit`, `--offset` (a page) |
| `get <template>` | `--settings-out <file>` (the whole layout), `--json` |
| `styles` | `--type <T>` (required): the style codes the type takes |
| `create` | `--type`, `--name` (required); layout flags below; `--style`, `--page-order`, `--parent <template>` |
| `update <template>` | `--name`; layout flags below; `--style`, `--page-order`, `--parent <template>` or `--no-parent` |
| `set-default <template>` | Makes it its type's default; prints the undo |
| `delete <template...>` | All or none; refused for a locked template and the last of a type |

Layout flags on `create` / `update` are CHANGES, merged onto the whole layout (the stored one on update, the type's default template on create): objects merge key by key, arrays and values replace whole.
- `--set path=value`: change one value; the value is read as JSON when it parses, else as text (repeatable).
- `--settings-file <file>`: a JSON object of changes (a whole layout from `get --settings-out` works too).

```bash
clio pdf-templates list --type INVOICE
clio pdf-templates update "Standard Invoice" --set colorTheme=calm --set documentTitle.title="Tax Invoice"
clio pdf-templates create --type INVOICE --name "Invoice with bank details" --set footerConfigs.enablePaymentsSection=true
clio pdf-templates set-default "Invoice with bank details"
clio pdf-templates update "Receipt" --page-order RECEIPT_FOLLOWED_BY_INVOICE --parent "Standard Invoice"
```

### `clio email-templates`: The emails sent with documents, and reminders and statements (8 tools)
The subject, message, copied addresses and (for reminders) schedule of each kind of email, one default per type. Every command that takes `<template>` accepts its resourceId or exact name; `--type` picks between two types that share a name. Rule 163 in the api skill has the details.

| Subcommand | Key flags |
|------------|-----------|
| `types` | `--type <T>`: the placeholders each type fills and its reminder schedule keys and values |
| `list` | `--limit` (max 100), `--offset`, `--format`: no bodies |
| `search` | `--name`, `--type`, `--status`, `--default`, `--filter`, `--sort`, `--order`, `--limit` (max 100), `--offset` |
| `get <template>` | `--type`, `--html` (each body as HTML too), `--json` |
| `create` | `--type`, `--name`, `--subject` (required); message flags below |
| `update <template>` | `--type`, `--name`, `--status ACTIVE\|INACTIVE`, `--no-cc` / `--no-additional-cc` / `--no-reminder` (empty that list); message flags below |
| `set-default <template>` | Makes it the default for its type; prints the undo. Refused for an INACTIVE template of a type sent with documents |
| `delete <template>` | Refused for a type's default |

Message flags on `create` / `update`:
- `--message <text>` or `--message-file <file>`: the email text, one line per line, `{{placeholders}}` as written. Written in the markup the web app's editor reads, so the template stays editable there.
- `--body-file <file>`: the body as HTML, sent as is, instead.
- `--subject`, `--currency-format`, `--cc <email>` (organization users), `--additional-cc "Name <email>"`, `--reminder KEY[=VALUE]` (each repeatable; a list replaces the stored one), `--receipt-template <template>` (collection requests).
- `--variants-file <file>`: invoices and credit notes, a JSON list of `{ paymentState, emailSubject, message }`. Their emails send these, not the template's own subject and message.

```bash
clio email-templates types --type INVOICE_PAYMENT_REMINDER
clio email-templates create --type INVOICE_PAYMENT_REMINDER --name "Gentle nudge" --subject "{{invoiceReference}} is due soon" --message-file nudge.txt --reminder BEFORE_DUE_DATE=3 --reminder ON_DUE_DATE
clio email-templates update "Gentle nudge" --status INACTIVE
clio email-templates set-default "Gentle nudge"
```

### `clio signature-profiles`: E-sign templates for quotes and purchase requests (7 tools)
Who signs a sale quote or purchase request, the invitation, reminder and completion emails, the reminder schedule, expiry and what happens once everyone signed; one default per document type. Every command that takes `<profile>` accepts its resourceId or exact name. Sending a document for signature is done in the app, not here. Rules: the api skill's rule 164.

| Subcommand | Key flags |
|------------|-----------|
| `list` | `--doc-type SALE_QUOTE\|PURCHASE_REQUEST`, `--json`, `--format` |
| `get <profile>` | `--json` (emails included) |
| `search` | `--name`, `--doc-type`, `--filter`, `--sort`, `--order`, paging flags |
| `create` | `--doc-type`, `--name`, `--invitation-subject`, `--invitation-body` (all needed); `--default`; profile flags below |
| `update <profile>` | profile flags below; fields left out keep theirs |
| `set-default <profile>` | Makes it its document type's default; prints the undo |
| `delete <profile>` | Refused for a document type's default |

Profile flags on `create` / `update`: `--input <file>` (the API body as JSON, for schedules and alerts; flags are set on top), `--description`, `--expiry-days`, `--on-expiry`, `--post-completion`, `--signer EXTERNAL:Name:email[:role]` or `--signer INTERNAL:userResourceId[:role]` (repeat, in signing order; replaces the signers), `--cc <email>` (repeat), `--reminder-subject` / `--reminder-body`, `--completion-subject` / `--completion-body`.

```bash
clio org-users search --email ann@ --json                                   # an internal signer's userResourceId
clio signature-profiles create --doc-type SALE_QUOTE --name "Large quotes" \
  --signer "EXTERNAL:Jane Tan:jane@example.com" --signer "INTERNAL:<userResourceId>:Director" \
  --invitation-subject "{{senderName}} has sent you a document to sign" --invitation-body "Please sign by {{expiryDate}}."
clio signature-profiles update "Large quotes" --post-completion AUTO_ACCEPT_AND_INVOICE
clio signature-profiles set-default "Large quotes"
```

### `clio pseudo-sql` (alias: `sql`): Read-only SQL over the curated reporting tables (6 tools)
A restricted SQL subset against Jaz's curated reporting schema, **not** the customer's database. SELECT only, single statement, 16384-char cap; the engine rejects DML, so there is no write verb.

| Subcommand | Key flags |
|------------|-----------|
| `preview [query]` | `--input <file>` |
| `export [query]` | `--input <file>`, `--out <abs-path>`, `--download`, `--no-wait`, `--timeout <s>` |
| `export-status <jobId>` | none |
| `schema [table]` | none |
| `syntax` | none |

The query comes from a positional argument, `--input <file>`, or stdin (`cat q.sql | clio sql preview`). Pick one; passing two is refused.

`preview` caps at 100 rows and renders at most 8 columns (use `--json` for all). Its `truncated` flag means MORE ROWS MATCH, not that the returned rows were cut.

`export` waits for the job by default and prints a download link that expires in ~15 minutes; `--out` (absolute paths only) or `--download` writes the CSV instead. `--no-wait` returns the jobId for `export-status` and cannot be combined with `--out`/`--download`/`--timeout`, which it would otherwise ignore. Anything other than a delivered file exits non-zero, including a COMPLETED job whose download failed.

`schema <table>` scopes the catalog to one table plus the joins touching it, and recomputes its counts. Table and column names come from here, syntax rules from `syntax` (both served by one endpoint).

### `clio deferrals`: Prepaid expenses and deferred revenue
| Subcommand | Key flags |
|------------|-----------|
| `get <id>` | `--json` |
| `search` | `--ref`, `--status`, `--category`, `--view-status`, `--end-date` (as-at), `--limit` |
| `create` | `--ref`, `--line <id...>`, `--type`, `--name`, `--start`, `--months`, `--amortization-account`, `--activate` (default is a draft that posts nothing), `--input` |
| `update <id>` | `--ref`, `--name`, `--start`, `--months`, `--activate`, `--input` (partial) |
| `delete <id>` | Any status; removes every posted row |
| `close-out <id>` | `--date` (used as given). Posts nothing: the remaining balance stays on the deferral account |
| `reopen <id>` | Undo a close-out |
| `totals` | `--category` (required), `--end-date` |
| `schedule <id>` | `--view-date` |
| `eligible-lines` | `--ref`, `--category`, `--from`, `--to`: `--limit` counts documents |
| `types` | `--category` |
| `accounts` | `--search-terms` |
| `mark-accounts` | `--account <id...>`, `--unmark`: changes org setup |
| `preview-schedule` | `--amount`, `--start`, `--months`, `--schedule <json>` |
| `bulk-upsert` | `--input <file>`: creates only, always ACTIVE, `YYYY-MM-DD` |
| `bulk-update` | `--input <file>`: partial rows, `resourceId` + `reference` required |

Reports: `clio reports generate deferrals-summary` and `deferrals-reconciliation-summary`.

### `clio inventory` (alias: `inv`): Inventory tracking
| Subcommand | Key flags |
|------------|-----------|
| `items` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `balance <itemId>` | `--json` |
| `create` | `--item-code`, `--name`, `--unit`, `--costing-method`, `--cogs-account`, `--purchase-account`, `--sale-account`, `--purchase-price` (required for FIXED), `--block-insufficient` (default) / `--no-block-insufficient`, `--input` |

All seven of `--item-code`, `--name`, `--unit`, `--costing-method`, `--cogs-account`, `--purchase-account` and `--sale-account` are required. `--cogs-account` must be a Direct Costs account and `--purchase-account` an Inventory account. There are no `--sale`/`--purchase` flags: the API rejects either as false once COGS is set, so both are always sent as `true`.

---

## Subscriptions & Schedulers

### `clio subscriptions` (alias: `subs`): Recurring subscriptions
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `create` | `--input` (full JSON body) |
| `update <id>` | `--input` (must include the `invoice` template; `status` kept when omitted) |
| `delete <id>` | |
| `cancel <id>` | |
| `search-scheduled` | `--limit`, `--offset`, `--all` |

### `clio schedulers`: Scheduled (recurring) transactions
| Subcommand | Key flags |
|------------|-----------|
| `list-invoices` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `list-bills` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `list-journals` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `create-invoice` | `--contact`, `--reference`, `--repeat`, `--start-date`, `--line-items`, `--input` |
| `create-bill` | `--contact`, `--reference`, `--repeat`, `--start-date`, `--line-items`, `--input` |
| `create-journal` | `--reference` (generated when omitted), `--repeat`, `--start-date`, `--entries`, `--input` |

Dynamic strings in schedulers: `{{Day}}`, `{{Date}}`, `{{Date+X}}`, `{{DateRange:X}}`, `{{Month}}`, `{{Month+X}}`, `{{MonthRange:X}}`, `{{Year}}`, `{{Year+X}}`

---

## Reports & Exports

### `clio reports`: Generate financial reports
```
clio reports generate <type> [flags]
```

Types: `trial-balance`, `balance-sheet`, `profit-loss`, `cashflow`, `aged-receivables`, `aged-payables`, `cash-balance`, `general-ledger`, `vat-ledger`, `equity-movement`, `bank-balance-summary`, `bank-reconciliation-summary`, `bank-reconciliation-details`, `fixed-assets-summary`, `fixed-assets-reconciliation-summary`, `deferrals-summary`, `deferrals-reconciliation-summary`, `aged-receivables-summary`, `aged-payables-summary`, `ledger-highlights`, `loans-summary`, `loans-roll-forward`, `loans-related-party`, `loans-interest`, `loans-maturity-analysis`, `loans-reconciliation-summary`

| Flag | Purpose |
|------|---------|
| `--from` | Start date (P&L, cashflow, equity, recon) |
| `--to` | End/snapshot date |
| `--currency` | Currency code override |
| `--group-by` | GL: ACCOUNT, CONTACT, TRANSACTION, RELATIONSHIP, CAPSULE · FA summary: ACCOUNT, TYPE, CATEGORY, STATUS |
| `--bank-account` | Bank account ID (for bank-recon-*) |
| `--limit` / `--offset` | GL only: rows per response (1-1000; omitted = whole report, up to 82,727 rows) and, with `--limit`, a ROW offset (next page = offset + limit) |
| `--all` / `--max-rows` | GL only: fetch every row in row-offset pages of `--limit` (default 1000), optionally stopping at `--max-rows` |
| `--account <id...>` | GL only: only these accounts (repeatable, max 100) |

Also: `clio reports pdf` (generate PDF from a message/document).

### `clio exports`: Data export downloads
| Subcommand | Key flags |
|------------|-----------|
| `download` | `--type`, `--format XLSX\|PDF`, `--start-date`, `--end-date`, `--currency`, `--tags`, `--contact`, `--template <template>` |

`--template` renders the report with one of the organization's report templates (resourceId or name), for profit-and-loss, balance-sheet, cashflow, equity-movement, trial-balance, general-ledger, tax-ledger, cash-balance, ar-report, ar-details-report, ap-report and ap-details-report. The template must be of that report's type; it is checked before the export is requested, because the API answers a mismatched or unknown template with an empty 200 and no file. Omit it to use the organization's default template.

---

## AI & Automation

### `clio magic`: AI document extraction
| Subcommand | Key flags |
|------------|-----------|
| `create` | one of `--file <path>` / `--url <url>` / `--html <string\|@file>`; `--type` (invoice, bill, credit-note-customer, credit-note-supplier, sale-quote, sale-order, purchase-request, purchase-order); `--merged` (split a multi-doc PDF; not for quotes/orders/requests); `--internal-notes` (max 3000). Max 10 MB per file. `--html` takes raw HTML (e.g. an email body), rendered to a PDF server-side. Encrypted PDFs: `name__pw__password.pdf`. |
| `status <workflowIds>` | Comma-separated workflow IDs |

### `clio quick-fix <entity>`: Bulk-update transactions
Entities: `invoices`, `bills`, `customer-credit-notes`, `supplier-credit-notes`, `journals`, `cash-entries`, `sale-schedules`, `purchase-schedules`, `subscription-schedules`, `journal-schedules`, and with `--line-items` only: `sale-orders`, `sale-quotes`, `purchase-orders`, `purchase-requests`

| Flag | Purpose |
|------|---------|
| `--ids <csv>` | Comma-separated resourceIds |
| `--line-items` | Target line items instead of transactions |
| `--attributes <json>` | Attributes JSON |
| `--date`, `--due`, `--tag`, `--contact`, `--account`, `--tax-profile` | Shorthand flags |
| `--input <file>` | Full request body from file |

### `clio ledger-find-fix`: Find & fix (recode) records across types, preview one change, apply it once
Types: `INVOICE`, `BILL`, `CUSTOMER_CREDIT_NOTE`, `SUPPLIER_CREDIT_NOTE`, `JOURNAL`, `CASH_ENTRY`

| Subcommand | Key flags |
|------------|-----------|
| `preview` | `--level` (`TRANSACTIONS`: contact, date, capsule, tags; `LINE_ITEMS`: account, classifiers; required), `--filter <json>`, `--change <json>`, `--input <file>` (`{"filter": …, "change": …}`; the flags replace its keys), `--json` |
| `apply <previewId>` | `--jot`, `--json`. Runs the preview once, within 30 minutes. Type it as `apply -- <previewId>`: a previewId can start with `-`, which would read as an option. Options go before `--`: `apply --json -- <previewId>`. Exits 1 unless every record changed (PARTIAL, FAILED, UNKNOWN) |

### `clio unapplied-payments`: Cash not yet applied to invoices or bills
Every write after `record` takes `--hash` (from `search` or the last write). A lost answer prints UNCONFIRMED with the read-back and exits 2 (never re-run it blind).

| Subcommand | Key flags |
|------------|-----------|
| `search` | `--id`, `--type` (`AR`/`AP`), `--ref`, `--account`, `--from`, `--to`, `--amount` (exact), `--min-amount`, `--max-amount`, `--currency-code`, `--sort` (`valueDate`, `totalAmount`, `reference`, `currencyCode`, `type`, `status`, `paymentMethod`, `createdAt`, `resourceId`), `--limit`, `--all`, `--json`. No contact filter |
| `record` | `--type` (`SALE`/`PURCHASE`), `--account`, `--method`, `--amount`, `--date`, `--currency`, `--rate`, `--contact`, `--reference`, `--notes`, `--draft`, `--input` |
| `update <id>` | `--hash`, `--reference`, `--notes`, `--method`, `--amount`, `--account`, `--date`, `--input` (for `children`) |
| `activate <id>` | `--hash`. Posts the draft |
| `attribute <id>` | `--hash`, `--attributions <json>` |
| `attach <id>` | `--hash`, `--payment <id>` |
| `detach <id> <childId>` | `--hash` |
| `delete <id>` | `--hash`. Deletes its payment records too, and releases a bank match (confirm first when matched) |
| `unbatch <id>` | `--hash`. Deletes it, keeps its payment records |
| `reconcile` | `--bank-record`, `--method`, `--contact`, `--reference`, `--amount` (must equal the bank record), `--rate` |

### `clio capsules`: Transaction grouping
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `get <id>` | `--json` |
| `search <query>` | `--limit`, `--offset` |
| `create` | `--title`, `--type`, `--input` |
| `update <id>` | `--title`, `--input` |
| `delete <id>` | |
| `types` | `--json` (list capsule types; gives the id `create --type` needs) |
| `create-type` | `--name`, `--description`, `--input` |
| `move` | `--transactions`, `--to`, `--from` |

To post a multi-step entry the registers do not hold (accrual, provision, dividend): `clio capsules create` for the capsule, then one `journals` / `bills` / `invoices` / `cash-in` / `cash-out` `create` per step with `capsuleResourceId` in the `--input` body.

---

## Jobs (Working Tools)

### `clio jobs`: job tools
Three working sub-tools. The job playbooks themselves (month-end close, GST/VAT filing, audit prep, ...) are reference docs in the jaz-jobs skill, not commands.

| Subcommand | Auth | Key flags |
|------------|------|-----------|
| `bank-recon match` | Offline | `--input` (bank records + transactions JSON), `--tolerance`, `--date-window`, `--max-group`, `--currency`, `--find-all`, `--json` |
| `payment-run outstanding` | Required | `--due-before`, `--currency`, `--supplier`, `--limit`, `--json` (outstanding bills grouped by supplier) |
| `document-collection ingest` | Only with `--upload` | `--source` (local dir, .zip, or share URL), `--type`, `--upload`, `--bank-account`, `--timeout`, `--json` |

---

## Judgment Journal

### `clio jots` · Judgment journal
| Subcommand | Key flags |
|------------|-----------|
| `create` | `--kind` (CLASSIFICATION, MATCH, SCOPE, ASSUMPTION, RISK, METHOD, RECOVERY, DEVIATION, NOTE), `--tier` (LOW, MEDIUM, HIGH, CRITICAL), `--call`, `--why`, `--ruled-out`, `--ref` (repeatable, grammar `TYPE:resourceId[#field][:RELATION]`), `--frame`, `--confidence`, `--cited-rule`, `--workflow-label`, `--agent-label`, `--idempotency-key`, `--input` (batch JSON), `--json` |
| `recall` | `--ref`, `--kind`, `--tier`, `--disposition-verb` (FLAG, REJECT, ENDORSE), `--freetext`, `--created-from`, `--created-to`, `--stats`, `--limit`, `--offset`, `--all`, `--max-rows`, `--format`, `--json` |
| `dispose <resourceId>` | `--verb` (FLAG, REJECT, ENDORSE), `--note`, `--json` |

Batch create via `--input` file or stdin (`{ "entries": [...] }`, 1-100 per call, per-entry acks). `recall` sort is pinned server-side: critical and withheld-write entries first, then newest. `--stats` adds per-credential disposition counts (in the JSON/YAML envelope for machine formats). An all-error batch exits 1.

---

## Organization

### `clio org`: Organization info
| Subcommand | Key flags |
|------------|-----------|
| `info` | `--json` (shows name, ID, currency, country, lock date, fiscal year) |

### `clio references`: Document numbering series
| Subcommand | Key flags |
|------------|-----------|
| `next` | `--type` (SALE, SALE_CREDIT_NOTE, PURCHASE, PURCHASE_CREDIT_NOTE, FIXED_ASSET, DEFERRAL, LEASE, LOAN, JOURNAL_MANUAL, SALE_QUOTE, SALE_ORDER, PURCHASE_REQUEST, PURCHASE_ORDER, CLAIM, PAYRUN), `--json`. Reading does not reserve the number; to number a create, pass the create command its own auto-ref flag |

### `clio transaction-defaults`: Numbering format and defaults per family
| Subcommand | Key flags |
|------------|-----------|
| `get <family>` | `--json`. `<family>` takes the `references next --type` values that have defaults: SALE, SALE_CREDIT_NOTE, PURCHASE, PURCHASE_CREDIT_NOTE, JOURNAL_MANUAL, CLAIM, PAYRUN, SALE_QUOTE, SALE_ORDER, PURCHASE_REQUEST, PURCHASE_ORDER |
| `update <family>` | `--prefix`, `--separator`, `--date-inclusion`, `--series-start`, `--series-offset`, `--currency`, `--due-days`, `--notes`, `--internal-notes`, `--input` (any other field as JSON), `--json`. Only what is sent changes, and `""` clears a note; put all of a family's changes in one command (back-to-back updates can undo each other); check the new format with `references next --type <family>` |

### `clio data-transfers`: Books in from another system (Xero, QuickBooks, Sage, MYOB)
| Subcommand | Key flags |
|------------|-----------|
| `upload [file]` | `--source-url`, `--file-name`, `--json`. One export per call (`.xlsx`, `.xls`, `.csv`, 10 MB), kept under its name; prints the `<fileName>=<fileUrl>` pair `preview` takes |
| `preview` | `--tier` (FOUNDATIONS or BALANCES), `--file "<fileName>=<fileUrl>"` (repeatable), `--as-at`, `--years`, `--source`, `--rate CUR:rate:YYYY-MM-DD` (repeatable), `--json`. Writes nothing; waits for the check (up to about 2 minutes) |
| `get-preview <previewId>` | `--json`. CHECKING, READY, NOT_READY or FAILED, with what is left to answer |
| `start <previewId>` | `--source`, `--rate` (repeatable), `--balance-without-aging`, `--json`. Not held (the operator typed it); writes the books; `rollback` undoes it once it ends. A lost answer may have started it: run `list` before anything else |
| `list` | `--limit` (max 100), `--offset`, `--format`, `--json`. Newest first, and whether one is running (`inProgress` in json and yaml; a notice beside a table, on stderr beside csv) |
| `get <resourceId>` | `--json`. Status only while it runs; once it ends, what it created, skipped and failed, by step |
| `cancel <resourceId>` | `--json`. Only while QUEUED or IN_REVIEW |
| `rollback <resourceId>` | `--json`. Only once it has ended (SUCCESS, PARTIAL_SUCCESS, FAILED or ROLLBACK_FAILED). Not held (the operator typed it); deletes the records it created, with any changes made to them since. The latest transfer goes first. Runs on after it answers: `get` shows how it ends |

### `clio org-users`: User management
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--limit`, `--offset`, `--all`, `--format`, `--json` |
| `search <query>` | `--limit`, `--offset` |
| `invite` | `--email`, `--first-name`, `--last-name`, `--role`, `--input` |
| `update <id>` | `--role`, `--input` |
| `remove <id>` | |

### `clio auth`: Authentication
See SKILL.md Auth Precedence section for full details.

---

## Utilities

### `clio attachments`: Transaction attachments
| Subcommand | Key flags |
|------------|-----------|
| `list` | `--type` (invoices, bills, journals, fixed-assets, cash-in-entries, etc.), `--id` |
| `add` | `--type`, `--id`, `<file>` |
| `delete <attachmentId>` | `--type`, `--id` (the transaction; the attachment id is positional) |

`list` renders the tabular view: pass `--format table` (the default) or `--format csv`.

### `clio help-center` (alias: `hc`): Help center search
```
clio hc <query>          # Search the Jaz help center (hosted, no sign-in)
clio hc "bank recon" --section settings --limit 3
```

### `clio export-records`: Export to XLSX
| Subcommand | Key flags |
|------------|-----------|
| `columns <entityType>` | `--json`: list exportable columns with paths and types |
| `preview <entityType>` | `--query`, `--filter`, `--columns`, `--sort-field`, `--sort-dir`, `--json` |
| `download <entityType>` | `--query`, `--filter`, `--columns`, `--sort-field`, `--sort-dir`, `--json` |

Valid entity types: INVOICE, BILL, CUSTOMER_CREDIT_NOTE, SUPPLIER_CREDIT_NOTE, SALE_PAYMENT, PURCHASE_PAYMENT, BATCH_PAYMENT, CONTACT, ITEM, CAPSULE, SCHEDULED_TRANSACTION, JOURNAL, BANK_RECORD, CASHFLOW_TRANSACTION, FIXED_ASSET, DEFERRAL, OPERATING_LEASE, LOAN, CHART_OF_ACCOUNT, TAX_PROFILE, CLAIM, EMPLOYEE_BALANCE, EMPLOYEE_PAYOUT, JOURNAL_SCHEDULE, PAYRUN, PURCHASE_ORDER, PURCHASE_REQUEST, SALE_ORDER, SALE_QUOTE. `--query` and `--filter` are mutually exclusive. Returns a download link (expires ~5 min).

### `clio background-jobs`: Background job tracking
| Subcommand | Key flags |
|------------|-----------|
| `search` | `--status`, `--type`, `--from`, `--to`, `--limit`, `--offset`, `--json` |
| `get <jobId>` | `--json`: poll a specific job by ID |

Universal async tracker: any operation returning a jobId (contacts bulk-upsert, items bulk-upsert, bank import, magic processing) can be polled here.

### `clio mcp`: MCP stdio server
Starts an MCP server for Claude Code / AI tool integration. Exposes all 572 operations.

### `clio init`: Skill installer
Installs AI agent skills into your project.

### `clio versions`: Version info
Shows CLI version, Node.js version, and platform info.

### `clio update`: Self-update
Updates to the latest version via npm.
