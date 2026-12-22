# Jaz for Claude

Jaz is an accounting platform built for businesses, finance teams, and accountants: IFRS-first, multi-currency, multi-user. This plugin connects Claude to your Jaz books and adds playbooks for the accounting work you run every month.

## What it does

The plugin has two parts.

**The Jaz connector.** Claude reaches Jaz through the hosted connector at `https://mcp.jaz.ai/connector/mcp`. Every accounting area (invoices, bills, payments, journals, bank reconciliation, fixed assets, reports, and the rest) has its own tools: one that reads, one that writes, and, where the area has deletes, one that deletes. Ask "what can you do?" to see the full list.

**Skills.** Playbooks Claude loads when the task calls for them, listed by the folder name each loads under:

- **jobs**: Use this skill for recurring accounting workflows: month/quarter/year-end close, bank reconciliation, GST/VAT filing, payment runs, credit control, supplier recon, audit prep, fixed asset review, and Singapore Form C-S tax computation. 12 job playbooks that sequence real platform tools into complete business processes. Also use when the user mentions closing the books, period-end, tax filing, or any operational accounting task.
- **conversion**: Use this skill when migrating accounting data into Jaz, importing from Xero, QuickBooks, Sage, MYOB, or Excel exports. Covers the full conversion pipeline: analyzing source files, mapping Chart of Accounts, contacts, tax profiles, and items, creating clearing accounts, running TTB (trial transaction balance), and verifying TB. The setup and opening balances go through the data transfer tools (upload, preview, start). Also use when the user mentions data migration, conversion, import, or switching accounting software, whenever a customer's prior system is Xero, QuickBooks, Sage, MYOB, or an Excel-based ledger.
- **jaz-pseudo-sql**: Use this skill when answering ad-hoc data questions that aren't covered by download_export (canonical reports: anomaly, audit, aging, P&L, BS, GL, statement of account) or search_* tools (entity listings with structured filters). Pseudo-SQL is a read-only DSL against Jaz's curated reporting schema: single SELECT statement, ≤100 row sync preview or full async CSV export. Tools: get_pseudo_sql_schema (live catalog, optional `table` filter), get_pseudo_sql_syntax (the static syntax guide), preview_pseudo_sql, export_pseudo_sql, get_pseudo_sql_export, run_pseudo_sql_and_download.
- **jaz-kit**: Use this skill when an accountant, bookkeeper, or owner is running real books in Jaz across one or more organizations: setting up a workspace, switching between clients, running a month/quarter/year close that survives across sessions, or clearing a queue of drafts for review. Triggers on "open <org>", "close the books for June", "what needs my review", "what's due", "add another organization".

## What the connector can do in your name

The connector acts with your Jaz sign-in, so it can do what your Jaz account can do in the organizations you name. Besides reading your books, it can:

- **Create, change and finalize records.** Finalizing a record posts it to your books.
- **Delete, void or cancel records.**
- **Record payments, refunds and payouts in your books.** It never moves money: no bank transfer or card charge is made.
- **Send email for you.** It can invite new users by email, email employees when their claims are approved, and switch on reminders and default sending of new documents to your customers.
- **Change access.** It can invite people to an organization and change what they can access.
- **Fetch files from links you share.** When you give it a Dropbox, Google Drive or OneDrive link to classify documents, the Jaz server downloads the files at that link.

Claude asks before it deletes a template or setting, switches on a reminder, turns on default sending to customers, or starts a data transfer.

## How to connect

1. Install the plugin.
2. Claude asks you to sign in to Jaz the first time it uses the connector. Sign in with your Jaz account and approve access.
3. Name the organization in your request when you belong to more than one, for example "in Acme Pte Ltd, list unpaid invoices".

The connector needs a Jaz plan with API access. The Free plan does not include it.

## What data goes where

- Your requests and the records Claude reads or writes travel over HTTPS between Claude and the Jaz connector at `mcp.jaz.ai`, which calls the Jaz API for you.
- When you share a Dropbox, Google Drive or OneDrive link, the Jaz server fetches the files at that link to classify them. Nothing is fetched from a link you did not give.
- Sign-in uses OAuth 2.1 with PKCE. Claude holds a scoped, time-limited token tied to your Jaz account. Your password never reaches Claude or the plugin.
- Access to each organization is checked on every call. The connector reaches only the organizations your Jaz account belongs to.
- The skills are markdown files read by Claude. They send nothing anywhere.

## Privacy

Jaz processes your accounting data under the Jaz privacy policy and terms at [jaz.ai/legal](https://jaz.ai/legal). To remove access, remove the connector in Claude. To report a security issue, email [build.with@jaz.ai](mailto:build.with@jaz.ai).

## Support

Help center: [help.jaz.ai](https://help.jaz.ai). Email: [build.with@jaz.ai](mailto:build.with@jaz.ai).

## License

MIT. See [LICENSE](LICENSE).
