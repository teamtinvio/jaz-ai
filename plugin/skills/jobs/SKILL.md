---
name: jaz-jobs
description: >-
  Use this skill for recurring accounting workflows: month/quarter/year-end
  close, bank reconciliation, GST/VAT filing, payment runs, credit control,
  supplier recon, audit prep, fixed asset review, and Singapore Form C-S tax
  computation. 12 job playbooks that sequence real platform tools into complete
  business processes. Also use when the user mentions closing the books,
  period-end, tax filing, or any operational accounting task.
license: MIT
compatibility: Works with Claude Code, Claude Cowork, Claude.ai, and any agent that reads markdown. For API payloads, read each operation's own parameters (describe_capabilities).
metadata:
  version: "10.0.0"
---

# Jobs Skill

You are helping an **SMB accountant or bookkeeper** complete recurring accounting tasks in Jaz: period-end closes, bank reconciliation, tax filing, payment processing, and operational reviews. These are the real jobs that keep the books accurate and the business compliant.

Operations are named as Jaz's tools name them (on the connector, through `<area>_read` / `<area>_write` / `<area>_delete` with `operation: "<name>"`); in a terminal, the jaz-cli skill gives the matching `clio` command.

> **Jaz-native, not generic.** Every job in this skill names specific Jaz tools (`search_invoices`, `quick_reconcile`, `bulk_finalize_drafts`, `reconcile_with_payments`, report tools like `generate_trial_balance`, `download_export`), Jaz reconciliation modes, and Jaz capsule patterns. It is NOT an interchangeable accounting workflow reference; it is the operating manual for running these processes through the Jaz platform tools. When the playbook says "match bank entries", it means start from `view_auto_reconciliation`, then apply the 5-phase cascade in `references/bank-match.md` and drive the `reconcile_*` tools directly, not "use any matching algorithm".

**Jobs combine accounting patterns, registers, and platform tools into complete business processes.** Each per-job reference is the only description of its job: it lists the phases, and for each step names the exact report tool, register operation, or API call to run, or the figure you compute yourself.

## How to run a job

You orchestrate the **real platform tools directly**, following the phase sequence in the per-job reference:

- **The per-job reference is your checklist.** Walk its phases in order and call the named platform tools: `search_invoices` / `search_bills` / `search_bank_records`, the `generate_*` report tools (`generate_trial_balance`, `generate_aged_receivables`, `generate_vat_ledger`, …), the register operations (`get_loan_totals`, `get_deferral_totals`, `get_lease_totals`, `get_fixed_asset_totals`, …), `reconcile_*`, `create_capsule`, `create_journal`, `bulk_finalize_drafts`, `update_account` lockDate, and so on. There is no "blueprint tool" or checklist command to call; the reference IS the plan.
- **Job helpers:** a few steps have a helper operation or need work you do yourself (see "Job helpers" below).

### Scheduled and computed entries

Jaz has no offline calculator. Two routes, in `references/building-blocks.md` § Scheduled entries:

1. **Registers post their own entries.** Fixed assets and their depreciation (`fixed_assets`, `fixed_asset_schedules`; a declining-balance asset is a custom schedule), prepaid expenses and deferred revenue (`deferrals`), leases and hire purchase (`leases`), loans and their later changes (`loans`, `loan_events`). Each has a preview that saves nothing (`preview_loan_schedule`, `preview_lease_rent_schedule`, `preview_deferral_custom_schedule`, `preview_fixed_asset_custom_schedule`, `calculate_fixed_asset_disposal`, `calculate_lease_termination`). Registers never post cash: a close step verifies what they posted against the ledger. If a register refuses (403), tell the user and offer route 2 with manual journals; do not use it unasked.
2. **Everything else you compute, then post.** ECL, IAS 37 provisions, accrued expenses, leave and bonus accruals, dividends, fixed-deposit interest: work the figure out with the method in `building-blocks.md`, show the working, then `list_capsule_types` + `create_capsule` and one `create_journal` / `create_cash_in` / `create_cash_out` per entry with `capsuleResourceId`. A fixed amount repeating every period can be one `create_scheduled_journal` instead of N journals.

FX revaluation is a check only: Jaz revalues foreign-currency balances itself, so never post your own figure.

## When to Use This Skill

- Closing the books for a month, quarter, or year
- Catching up on bank reconciliation (with automated pre-matching)
- Collecting and uploading client documents (invoices, bills, bank statements)
- Preparing GST/VAT returns for filing
- Running a payment batch to clear outstanding bills
- Chasing overdue invoices (credit control)
- Reconciling supplier statements against AP ledger
- Preparing for an audit or tax filing
- Reviewing the fixed asset register

## Job Catalog

### Period-Close Jobs (Layered)

Period-close jobs build on each other. Quarter = month + extras. Year = quarter + extras. Each reference covers the full run and marks which phases are the extras.

| Job | Reference | Description |
|-----|-----------|-------------|
| **Month-End Close** | `references/month-end-close.md` | 5 phases: pre-close prep, accruals, valuations, verification, lock. The foundation. |
| **Quarter-End Close** | `references/quarter-end-close.md` | Month-end for each month + GST/VAT, ECL review, bonus accruals, intercompany, provision unwinding. |
| **Year-End Close** | `references/year-end-close.md` | Quarter-end for each quarter + true-ups, dividends, retained-earnings rollover, audit prep, final lock. |

### Ad-Hoc Jobs

| Job | Reference | Description |
|-----|-----------|-------------|
| **Bank Recon** | `references/bank-recon.md` | Clear unreconciled items: match, categorize, resolve. **Match to EXISTING open bills/invoices/payments (`reconcile_with_payments`) is the primary path; create-new only when nothing matches.** Drive end-to-end via the `view_auto_reconciliation` decision gate: per-entry, so fetch ids with `search_bank_records` first (auto-commit `autoCommitEligible` suggestions, checkpoint the rest; see `references/bank-recon.md` Step 4a). Cascade matcher: `references/bank-match.md` (no operation; you apply it). |
| **Document Collection** | `references/document-collection.md` | Scan and classify client documents from local directories and cloud links (Dropbox, Drive, OneDrive). Outputs file paths for upload via Jaz Magic. Ingest: `classify_documents`, then `extract_documents`. |
| **GST/VAT Filing** | `references/gst-vat-filing.md` | Tax ledger review, discrepancy check, filing summary. |
| **Payment Run** | `references/payment-run.md` | Select outstanding bills by due date, process payments. Outstanding bills: `search_bills` (`status: "UNPAID,PARTIALLY_PAID"`, `dueDateTo`). |
| **Credit Control** | `references/credit-control.md` | AR aging review, overdue chase list, bad debt assessment. Run on-demand when AR aging deteriorates. |
| **Supplier Recon** | `references/supplier-recon.md` | AP vs supplier statement, identify mismatches. Run for major suppliers and at year-end for audit AP confirmations. |
| **Audit Preparation** | `references/audit-prep.md` | Compile reports, schedules, reconciliations for auditor/tax. |
| **FA Review** | `references/fa-review.md` | Fixed asset register review, disposal/write-off processing. Run as part of year-end. |
| **Statutory Filing** | `references/sg-tax/wizard-workflow.md` | Corporate income tax computation (Form C-S and the capital allowance schedule). See the SG Form C-S section below. |

## How Jobs Work

Each per-job reference is a **phased checklist** of steps. Each step names:

- **API call**: the exact platform tool + request body to execute the step
- **Register or method**: the register operation that holds the schedule, or the method for a figure you compute yourself
- **Verification check**: how to confirm the step was completed correctly
- **Conditional flag**: steps that only apply in certain situations (e.g., "only if multi-currency org")

Steps that carry real judgment (hold, defer, accept a variance, resume after a failure) also name the jot to record at that moment via the `jot` tool. Mechanical steps never do: a jot marks a choice among real alternatives, not activity.

For payload shapes, read the operation's own parameters: `describe_capabilities` with its namespace (on the connector, `capabilities_read`).

## Job helpers

| Step | Operation | Notes |
|------|-----------|-------|
| Bank recon pre-match | none | Start with `view_auto_reconciliation`; for the rest, apply the cascade in `references/bank-match.md` (tolerance 0.01, date window 14 days) to `search_bank_records` + `search_cashflow_transactions` rows. |
| Payment run outstanding bills | `search_bills` | `status: "UNPAID,PARTIALLY_PAID"`, `dueDateTo: <cutoff>`, `contactId` (resolve the supplier with `search_contacts` first; `contactName` is a contains match), `currencyCode`, `view: "full"`; group by supplier yourself. |
| Document collection ingest | `classify_documents`, then `extract_documents` | `source`: a cloud share link or .zip link (or a .zip attached); then `collectionId`, plus `bankAccountId` for bank statements. |

Form C-S and the capital allowance schedule have no operation; see the Singapore Form C-S section below.

## Relationship to Other Skills

| Skill | Role |
|-------|------|
| **Operation parameters** | `describe_capabilities` (on the connector, `capabilities_read`) gives each operation's exact parameters |
| **jaz-jobs** (this skill) | Combines the registers, the methods in `references/building-blocks.md` and platform tools into sequenced, verifiable business processes |

## Supporting Files

- **[references/building-blocks.md](./references/building-blocks.md)**: Shared concepts: accounting periods, lock dates, period verification, conventions
- **[references/month-end-close.md](./references/month-end-close.md)**: Month-end close: 5 phases, ~18 steps
- **[references/quarter-end-close.md](./references/quarter-end-close.md)**: Quarter-end close: monthly + quarterly extras
- **[references/year-end-close.md](./references/year-end-close.md)**: Year-end close: quarterly + annual extras
- **[references/bank-recon.md](./references/bank-recon.md)**: Bank reconciliation catch-up
- **[references/bank-match.md](./references/bank-match.md)**: Bank reconciliation matcher: 5-phase cascade algorithm (1:1, N:1, 1:N, N:M matches)
- **[references/document-collection.md](./references/document-collection.md)**: Document collection: scan, classify, upload; local + cloud (Dropbox, Drive, OneDrive)
- **[references/gst-vat-filing.md](./references/gst-vat-filing.md)**: GST/VAT filing preparation
- **[references/payment-run.md](./references/payment-run.md)**: Payment run (bulk bill payments)
- **[references/credit-control.md](./references/credit-control.md)**: Credit control / AR chase
- **[references/supplier-recon.md](./references/supplier-recon.md)**: Supplier statement reconciliation
- **[references/audit-prep.md](./references/audit-prep.md)**: Audit preparation pack
- **[references/fa-review.md](./references/fa-review.md)**: Fixed asset register review

## Tax Computation: Singapore Form C-S

Corporate income tax computation for Singapore-incorporated companies. The AI agent acts as the **tax wizard**, pulling data from Jaz, classifying GL items, asking the user targeted questions, and assembling the input for the Form C-S computation.

**Scope:** Form C-S (revenue ≤ $5M, 18 fields) and Form C-S Lite (revenue ≤ $200K, 6 fields). NOT Form C.

### How It Works

```
┌──────────────────────────────┐     ┌───────────────────────────────┐
│  Reference Docs (this skill) │     │  Form C-S Computation          │
│  "The Wizard Script"         │     │  (no Jaz operation runs it)    │
│  - Guides AI agent           │     │  - Pure deterministic math     │
│  - Operations to call        │     │  - Structured input            │
│  - Questions to ask user     │     │  - Outputs workpaper +         │
│  - Classification rules      │     │    Form C-S fields +           │
│  - SG tax rules reference    │     │    carry-forwards              │
└──────────────┬───────────────┘     └───────────────┬───────────────┘
               │                                      │
               └────────►  AI Agent  ◄────────────────┘
                    1. Reads reference docs
                    2. Pulls Jaz data (report operations)
                    3. Classifies GL items
                    4. Asks user questions
                    5. Assembles the input
                    6. Computes Form C-S + capital allowances
                    7. Presents results + filing guidance
```

### Running the computation

No Jaz operation computes Form C-S or the capital allowance schedule, and the Jaz app has no screen for it. Compute both yourself, field by field, from the rules in `references/sg-tax/` (the order in `wizard-workflow.md`, rates and caps in `capital-allowances-guide.md`, `exemptions-and-rebates.md` and `losses-and-carry-forwards.md`), showing the working for every figure in the workpaper. Two modes, as before:

- **Full computation:** the assembled wizard input (YA, basis period, revenue, accounting profit, add-backs, further deductions, capital allowances, exemption type, brought-forward losses / CA / donations).
- **Simple mode:** YA, revenue, profit, depreciation and exemption type only, for a quick estimate.
- **Capital allowance schedule (standalone):** per asset, its cost, category and acquisition date for the YA.

In a terminal, the jaz-cli skill's statutory-filing engine runs the same computation.

### Tax Reference Files

- **[references/sg-tax/overview.md](./references/sg-tax/overview.md)**: SG CIT framework: 17% rate, YA concept, Form C-S eligibility, key deadlines
- **[references/sg-tax/form-cs-fields.md](./references/sg-tax/form-cs-fields.md)**: All 18 Form C-S + 6 C-S Lite fields with IRAS labels and CLI mapping
- **[references/sg-tax/wizard-workflow.md](./references/sg-tax/wizard-workflow.md)**: Step-by-step wizard procedure for AI agents (the main playbook)
- **[references/sg-tax/data-extraction.md](./references/sg-tax/data-extraction.md)**: How to pull P&L, TB, GL, FA data from Jaz API for tax purposes
- **[references/sg-tax/add-backs-guide.md](./references/sg-tax/add-backs-guide.md)**: Classification guide: which expenses are non-deductible
- **[references/sg-tax/capital-allowances-guide.md](./references/sg-tax/capital-allowances-guide.md)**: CA rules per asset category with IRAS sections
- **[references/sg-tax/ifrs16-tax-adjustment.md](./references/sg-tax/ifrs16-tax-adjustment.md)**: IFRS 16 lease reversal procedure
- **[references/sg-tax/enhanced-deductions.md](./references/sg-tax/enhanced-deductions.md)**: R&D, IP, donations 250%, S14Q renovation
- **[references/sg-tax/exemptions-and-rebates.md](./references/sg-tax/exemptions-and-rebates.md)**: SUTE, PTE, CIT rebate schedule
- **[references/sg-tax/losses-and-carry-forwards.md](./references/sg-tax/losses-and-carry-forwards.md)**: Set-off order, loss/CA/donation carry-forward rules
