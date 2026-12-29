# Changelog

## [11.4.4] - 2026-12-29

### Fixed
- Clio in Jaz: `/for-approval` no longer lists orders that Jaz Magic made and that wait for review. They are not approvals.

## [11.4.3] - 2026-12-29

### Fixed
- Clio in Jaz: `/for-approval` finds waiting invoices, bills and credit notes by their approval status, and gives each type's count from its own search.
- Clio in Jaz: answers to slash commands are told not to add counts of different record types together.

## [11.4.2] - 2026-12-29

### Added
- API reference skill: Safe Retries, how to send a create with an `Idempotency-Key` so that repeating it makes no second record, and what to do with each answer. For requests you send to the API yourself.
- API skills: read one background job by its ID over REST (`GET /background-jobs/{jobId}`).

### Fixed
- The skills no longer say to retry a failed create. After a timeout or a server error the record may exist: look it up first.
- The skills name `CANCELLED` as a final status of a background job. An agent that follows them stops waiting for a cancelled job.
- README: links that open on GitHub, the second Claude Code install step, where to create an API key, and one place for each fact.

## [11.4.1] - 2026-12-29

### Fixed
- When you no longer have access to any organization, the connector and `clio auth login` say so and what to do.
- `clio auth organizations` keeps your saved organizations when Jaz does not return the list.

## [11.4.0] - 2026-12-29

### Added
- Reports carry their own totals: `generate_trial_balance`, `generate_cash_balance`, `generate_vat_ledger`, `validate_drafts`, and `generate_general_ledger` for the accounts asked for (opening, debits, credits and closing). Quote them instead of adding up rows.
- Reading a sales or purchase summary file returns `byContact`: customers or suppliers ranked by net amount, credit notes deducted.
- Clio in Jaz acts on slash commands, such as `/overdue`, `/cash` and `/close-check`.

### Fixed
- Reading a file made earlier in the same conversation works when its link was copied with a mistake.

## [11.3.1] - 2026-12-26

### Fixed
- A report pack that runs out of time still says to ask for fewer sections, periods or lines, whichever way the API words the timeout.

## [11.3.0] - 2026-12-24

### Added
- Headings and notes between the lines of an invoice, customer credit note, sale quote, sale order or catalog (`textRows`). On an update, leave them out to keep them, send a list to replace them, or an empty list to remove them. Changing only the headings leaves an invoice awaiting approval pending.
- A payrun posting rule can record one payout journal for all the payslips paid together (`payoutBatchType`, `clio payrun-posting-rules create --payout-batch-type`).

### Changed
- Recording and voiding payrun payouts say when one journal covers several payslips: voiding it reopens every payslip on it.
- Bulk fixed asset updates list the two depreciation rate types, PERCENTAGE and YEAR.

## [11.2.2] - 2026-12-24

### Changed
- The skills in the Claude directory plugin no longer carry a version number. The plugin itself still does.

## [11.2.1] - 2026-12-24

### Changed
- Updating a taxed scheduled journal no longer needs `taxInclusion`: leave it out and the saved setting is kept.
- Updating or finalizing a journal no longer reads it first to keep its tax settings; the API keeps them.

### Fixed
- Bulk journal upload says how tax is read: amounts include tax unless `taxInclusion` is false.
- Bulk journal upload says it only creates: a reference already in use posts a second journal.

## [11.2.0] - 2026-12-24

### Added
- Roll back a data transfer that has ended (`rollback_data_transfer`, `clio data-transfers rollback`): the records it created are removed. The assistant asks you first. If a later transfer is still in place, that one is rolled back first.

### Fixed
- Clio no longer says a data transfer cannot be undone.

## [11.1.1] - 2026-12-24

### Fixed
- Creating a journal or scheduled journal takes a tax profile on each line and `taxInclusion`, and lines that balance only after tax are no longer refused.
- Turning tax off on a scheduled journal also removes the tax profiles from the lines sent.

## [11.1.0] - 2026-12-23

### Added
- Help-center search covers every help.jaz.ai article, including payruns, orders, GST and SST forms, and e-invoicing.

### Changed
- Help-center search returns the passages that answer the question, not the start of the article.
- Help-center search finds misspelt words.

## [11.0.2] - 2026-12-22

### Removed
- Claude directory plugin leaves out Jaz Kit and document collection; both stay in the terminal plugin.

## [11.0.1] - 2026-12-22

### Fixed
- Claude directory plugin is listed as "Jaz", with its support, repository and documentation links.

## [11.0.0] - 2026-12-22

### Removed
- Singapore Form C-S computation: the Statutory Filing job, `clio jobs statutory-filing` and `/jaz-tax-sg`.

## [10.0.0] - 2026-12-22

### Added
- Claude directory plugin in `plugin/`: the Jaz connector plus the jobs, conversion, pseudo-SQL and Jaz Kit skills.

### Changed
- Jobs, conversion, pseudo-SQL and Jaz Kit skills name Jaz's operations, so they work through the connector.

### Removed
- The offline financial calculators (the `calculate` tool and `clio calc`). Leases, loans, deferrals and fixed assets are handled in their registers.
- The transaction-recipes (jaz-recipes) skill. Leases, loans, prepaid expenses, deferred revenue and fixed assets are handled in their registers, and the close playbooks in the jobs skill carry the formulas for accruals, provisions, ECL and FX revaluation.

## [9.29.2] - 2026-12-22

### Changed
- Tools on the mcp.jaz.ai/connector/mcp address name the Jaz API they call.

## [9.29.1] - 2026-12-22

### Changed
- Delete tools on the mcp.jaz.ai/connector/mcp address describe only what they do.
- Tools on the mcp.jaz.ai/connector/mcp address have shorter descriptions, so the whole list loads faster.

## [9.29.0] - 2026-12-21

### Added
- New connector address, mcp.jaz.ai/connector/mcp: each area has its own read, write and delete tools.

## [9.28.2] - 2026-12-21

### Fixed
- Locking or unlocking an account is no longer reported as failed when it worked but the change took a moment to show.

## [9.28.1] - 2026-12-21

### Added
- Set or remove period lock dates on many accounts in one bulk chart of accounts call (up to 500).

### Fixed
- Removing an account's lock date now removes it; before, the lock stayed while the update reported success.
- A bulk chart of accounts edit keeps each account's lock date unless the row changes it.
- Moving a lock date earlier waits for your confirmation, since it reopens a locked period.
- A lock date the platform did not apply is reported, never shown as done.

## [9.28.0] - 2026-12-21

### Added
- Inventory item create takes a purchase price, which a Fixed Cost item needs.

### Changed
- New inventory items block stock going below zero by default, as in the app; `--no-block-insufficient` turns it off.

### Fixed
- Purchase orders are created active: they have no draft, and the draft option no longer applies to them.
- Deleting a voided order, a voided quote or request, or an order still for review now works.
- A Fixed Cost inventory item with no purchase price is refused with a clear message before it is sent.
- Sales and purchase order lines no longer need an account, as in the app.
- Order, inventory and e-sign expiry guidance now matches what the app does.
- Foreign-currency guidance says a document with no rate for its date needs one sent.

## [9.27.3] - 2026-12-20

Internal update to the Clio service. No user-facing changes since 9.27.2.

## [9.27.2] - 2026-12-19

Internal update to the Clio service. No user-facing changes since 9.27.1.

## [9.27.1] - 2026-12-19

Internal update to the Clio service. No user-facing changes since 9.27.0.

## [9.27.0] - 2026-12-19

Internal hosted-agent model update. No user-facing changes since 9.26.13.

## [9.26.13] - 2026-12-19

Internal update to the Clio service. No user-facing changes since 9.26.12.

## [9.26.12] - 2026-12-19

Internal update to the Clio service. No user-facing changes since 9.26.11.

## [9.26.11] - 2026-12-18

Internal update to the Clio service. No user-facing changes since 9.26.10.

## [9.26.10] - 2026-12-18

Internal update to the Clio service. No user-facing changes since 9.26.9.

## [9.26.9] - 2026-12-18

Internal update to the Clio service. No user-facing changes since 9.26.8.

## [9.26.8] - 2026-12-18

### Fixed
- The extension starts again in Claude Desktop 19.39161, where it closed at launch with "Server disconnected".

## [9.26.7] - 2026-12-18

### Changed
- Sign-in and plan messages in chat show labelled links (Settings > Subscription) instead of long web addresses.

### Fixed
- Reaching the 30-day limit on new records no longer asks to upgrade: it names the day to try again and who to contact.
- A batch refused at the 30-day limit says how many records it needs and how many still fit.
- `clio mcp-call` now includes when a daily or 30-day limit resets, and that retrying will not help.

## [9.26.6] - 2026-12-18

Internal update to the Clio service. No user-facing changes since 9.26.5.

## [9.26.5] - 2026-12-18

### Changed
- The AI usage limit message gives a date to try again (`16 Jan 2027`), or `tomorrow` within 24 hours.
- The daily API limit message reads "API usage limit reached for today. It resets tomorrow."

## [9.26.4] - 2026-12-18

### Changed
- With no API key set, the Claude Desktop extension says to subscribe first, then where to create a key and enter it.
- Other local MCP setups with no sign-in say to sign in, and to subscribe if the organization is on the Free plan.
- A request the organization's plan does not include links straight to its Subscription screen.

### Fixed
- `clio auth add` no longer calls a working key invalid when the organization's plan has no API access.
- `clio auth login` and `clio auth select` say when the organization's plan has no API access, with a link to subscribe.

## [9.26.3] - 2026-12-17

### Fixed
- When an organization reaches its daily API call limit, the CLI and MCP tools show the limit message, including when to try again, and no longer retry the call.

## [9.26.2] - 2026-12-17

Internal update to the Clio service. No user-facing changes since 9.26.1.

## [9.26.1] - 2026-12-17

### Security
- Fetching a file or link refuses internal and private addresses written in any IPv6 form, including IPv6 forms that carry an IPv4 address (such as `[::ffff:10.0.0.1]`). Only public IPv6 addresses are fetched.
- A redirect to a bare internal IP address is refused, as a direct link to one already was.
- CSV and audio attachments in chat, email and Telegram are fetched through the same address checks as every other link.
- Every download has an overall time limit, so a server that sends data very slowly can no longer hold a request open.

### Changed
- `--timeout` sets the total time allowed for a download, in milliseconds. The default grows with the size of the file allowed, and `--timeout` only raises it.

## [9.26.0] - 2026-12-16

### Added
- `convert_claims_to_journal` and `clio claims convert` set the date and reference of the reimbursement payouts they record: `payoutValueDate` / `--payout-date` (on or after the journal date; defaults to it) and `payoutReference` / `--payout-reference` (up to 255 characters; generated if left out).
- The API reference documents the two refusals: a payout date before the journal date, and a payout reference over 255 characters.

## [9.25.6] - 2026-12-15

### Fixed
- The hosted connector is harder to knock offline with a flood of invalid sign-ins.

## [9.25.5] - 2026-12-14

### Fixed
- Bank rule guidance names the real allocation types, `PERCENTAGE` and `FIXED_AND_PERCENTAGE`. It no longer offers `FIXED`, which the platform never accepted. Percentage lines are required under both types and must total 100; `FIXED_AND_PERCENTAGE` also needs fixed lines, which are taken first.
- The column-mapping example now uses `FIXED_AND_PERCENTAGE` with a 100% line for the remainder, instead of a fixed-only rule the platform refuses.
- A fixed line that takes its amount from a column leaves `amount` out; an amount sent with it is ignored, not rejected. Fixed amounts above an entry's amount fail the rule for that entry.

## [9.25.4] - 2026-12-14

### Changed
- Page tools `list_visible_rows` and `set_list_view` take an optional `limit` (1 to 100) to return only the first rows.
- Browser agents' `set_form_fields` takes a contact, a line's account or a payment or shipping account by exact name.
- Nothing changes in the MCP tools, the `clio` CLI or the Claude extension.

## [9.25.3] - 2026-12-14

### Changed
- Tool errors carry the API's own error code whenever it sends one.
- Bulk payrun finalize rejects an unknown or misplaced field before anything is posted.

### Fixed
- Unposting a payrun with recorded payouts now says to void the payouts first.
- A missing Accounting role on finalize, unpost, void or payouts names the role each step needs.
- Generating payslip PDFs for a payrun the user cannot see explains why.
- The pay detail edit tool no longer says the web app locks a pay detail a payslip has used.

## [9.25.2] - 2026-12-14

**The dashboard page-tool list now matches the live dashboard.**

- Browser agents get four more page tools: `get_report` reads the report on screen, totals included; `set_form_fields` fills many fields of an open form in one call; `open_form_editor` opens a form's notes, tags, discount, payment or address editor; and `create_draft_sale_credit_note` saves a draft customer credit note.
- Clio no longer lists `get_form`. The dashboard keeps form tools for browser agents only, so Clio could not use it. Clio keeps its 9 page tools for reading and moving around the dashboard.
- Nothing changes in the MCP tools, the `clio` CLI or the Claude extension.

## [9.25.1] - 2026-12-12

### Changed
- Payruns show who created them, and cancelled payruns show their cancellation reason.
- Payout rows with unsupported fields are rejected before anything is recorded.

### Fixed
- Partial payrun payouts now record the amount given, not the full payslip amount.
- Payslip refresh results no longer report failed payslips as rebuilt.

## [9.25.0] - 2026-12-11

### Added
- Bulk submit and bulk cancel for payruns (`clio payruns bulk-submit`, `clio payruns bulk-cancel --reason`).
- Optional reason when rejecting payruns in bulk (`clio payruns bulk-reject --reason`).

## [9.24.0] - 2026-12-11

**Clio can change the order an invoice or bill belongs to, and line discounts keep their type.**

- Clio can link an invoice to a sale order or a bill to a purchase order, move it to another order, or remove the link, on draft and active documents. Other edits keep the order as it is.
- Clio can give a line a discount as a percentage or an amount when it creates an invoice, bill, credit note or order. A line keeps its discount, and a percentage stays a percentage, when Clio adds or changes lines or finalizes a document, and in the `draft finalize` commands.
- Clio can update the details of an active credit note.

## [9.23.3] - 2026-12-10

Internal update to the Clio service. No user-facing changes since 9.23.2.

## [9.23.2] - 2026-12-09

**Clio now follows Jaz's rules for editing claims, creating payruns and recording payouts.**

- A claims Manager or Admin can edit a claim that is waiting for approval or already approved, an unposted one too. The claim keeps its status and employee, and an approved claim also keeps its claim profile, approver, currency and exchange rate. The claim's own employee can still edit it only while it is a draft. Clio used to say that only a draft could be edited. Finalized, rejected and cancelled claims still cannot be edited; for a finalized one, Clio says to unpost it first.
- A payrun needs a reference when it is created: `clio payruns create` needs `--ref` as well as `--currency`, and `clio references next --type PAYRUN` gives the next number in your payrun numbering. Before, Clio said the currency was enough. A payrun also keeps its reference: Clio can change it but no longer offers to clear it, and `clio payruns update` no longer takes `--clear-ref`.
- Recording payouts again with the same `--hash` and the same details returns the payouts already started, whether they are still running or finished, instead of recording them twice. Only payouts that failed without paying anyone free their hash. Without a hash, each request records new payouts, so Clio checks the run before recording again.

## [9.23.1] - 2026-12-09

In the Jaz app's chat, Clio opens a record you ask for on your page, a draft too, instead of giving you a link, and it opens it without asking you first. If the page refuses its first try, it corrects the call and tries once more. It gives a link only when the record cannot be opened on the page, and says why.

## [9.23.0] - 2026-12-08

**Payruns can go through approval: a preparer submits a run, and a manager approves it, sends it back or rejects it.**

- Submit a draft run for approval (`clio payruns submit`). It is locked while it waits. Clio submits only when you ask.
- A manager can approve a run that is waiting, as they approve a draft. They can also send it back with a message saying what to change (`clio payruns request-changes`, or `bulk-request-changes` for several runs), or reject it (`clio payruns reject`, or `bulk-reject`). A run sent back is a draft again: fix it and submit it again. Clio sends a run back with your own words and asks for them if you gave none.
- Cancel a draft or a run that is waiting (`clio payruns cancel`), with your reason. Rejecting and cancelling are final and post nothing, so Clio asks for your yes first, naming the run. A rejected or cancelled run can be deleted.
- Search for runs sent back for changes. A run shows who sent it back, by name, and their message.
- Payruns roles: a Payruns Preparer sees, edits, submits and cancels only their own runs, and cannot approve, send back, reject, post or record payouts. When the role does not allow a step, Clio says so and, for an approve, offers to submit the run instead. A run Clio cannot find may belong to someone else. A preparer's payslips leave out bank details, and Clio does not read that as no bank account.
- Voiding a recorded payout now says what happens: its journal is voided and deleted, and the payslip owes that amount again.

## [9.22.0] - 2026-12-06

**The statement of changes in equity can compare any periods you choose.**

- Ask for the equity movement report against periods of your own: each one, a start and an end date, becomes a column after the main period, in the order given. Comparing with previous months, days, quarters or years works as before.
- Jaz refuses custom periods asked for without their dates, and dates sent without asking for custom periods.

## [9.21.0] - 2026-12-05

**Report packs can be downloaded as Word documents.**

- Ask for a report pack as a Word document, or run `clio report-templates download-pack --output-format DOCX`. PDF stays the default.
- A pack too large for Word, or one that cannot be made as Word, is refused with a note to download the PDF instead. Clio never hands over a PDF in place of the Word document asked for.

## [9.20.0] - 2026-12-03

**Payruns follow Jaz's new approval flow: a run is approved, then finalized.**

- A payrun goes from draft to approved (Processed, locked) to finalized (its journal posted). New: approve one run or several (`clio payruns approve`, `clio payruns bulk-approve`). Only an approved run can be finalized.
- A payrun can be created with only its currency. The reference, name, pay frequency, period and payment date can follow; approving needs them all.
- The posting rule is chosen when a run is finalized, not on the run or the pay profile. Leaving it out uses the organization's default rule.
- Before posting, Clio shows the journal (each account and amount, its date and posting rule) and asks again, then posts with that same rule and date, so a default rule changed in the meantime cannot change it. Approving and posting each wait for your yes. `clio payruns preview-journal` prints the lines, date and rule to pass to `finalize`.
- Checking a draft lists everything that would stop it being approved and posted.
- Unposting takes a finalized run back to approved. Only an approved run can be voided, and Clio leaves voiding to the web app. A draft or void run can be deleted.
- Recording payouts: if an answer from Jaz is lost, Clio names the key to send again with and says to check the payouts first, so a payout is not recorded twice. The same goes for creating a payrun.

## [9.19.0] - 2026-12-03

**An employee import can set up each employee's pay.**

- Import rows take a pay profile and the day pay starts from (Payruns). A new Payruns employee, or one switched to Payruns with no pay yet, needs both; any other row may leave both out, never one alone.
- The import preview shows each row's pay change (new, a moved start day, or none), the pay profile and the start day.
- A start day that is not a real date is refused before anything is sent, naming the row. Every other refused row comes back from Jaz with its row and column, and nothing is saved.
- An employee who already has pay keeps it: a different profile is set up as new pay on the employee's Pay tab, not through the import. When an import saves an employee but not their pay, Clio says so and where to set it.
- Adding, changing, removing or importing employees needs the Employees Admin role, for the signed-in user or the API key. Clio says so when it is missing.

## [9.18.0] - 2026-12-02

**Claims use Jaz's new claim statuses, and claims can email the employee when they are approved.**

- Claim statuses are now For Approval (was Submitted), Processed (approved, not posted yet; was Approved) and Finalized (posted; was Converted). Draft, Rejected and Cancelled are unchanged. Searches, the CLI and the claim tools all use the new names.
- A claim search that asks for an old status name is refused with the new name to use, instead of quietly finding nothing.
- Only a draft claim can be edited. When an edit is refused, Clio says what to do for the claim's status: request changes on a claim waiting for approval, post again or reject a processed claim, unpost a finalized one first.
- New setting on claims and claim profiles: email the employee when their claim is approved (`--approval-email` / `--no-approval-email` on the CLI). Leaving it out never changes it.
- Rejected claims show in red in the CLI.

## [9.17.1] - 2026-12-02

Clio can now say who created or changed records. When search results do not carry a detail it needs, it checks the export columns (Created By, Updated By, Created On, Updated On) before saying it cannot answer, and it reads manual journals as well as invoices, bills, credit notes and cash entries. It also knows the organisation's time zone from its country, including on the day the clocks change, so "today" starts at local midnight, not UTC midnight. A refused export no longer sends Clio to the tax profile search.

## [9.17.0] - 2026-12-02

**The ChatGPT app gets the company's setup: items and inventory, the chart of accounts, tags, custom fields, tracking categories, transaction groups, currencies and tax profiles.**

- In ChatGPT, Jaz can now list, add, change and remove items, catalogs, tags, custom fields, tracking categories and transaction groups, read inventory balances and purchased items, manage ledger accounts and mark deposit accounts, add currencies and set their exchange rates, and read, add and change tax profiles, as it already can in Claude.
- It can also read tax return filings, keep the company's bookmarks, move transactions between transaction groups, and give you a link to any screen or record in the Jaz app.
- That is 68 more actions, each its own tool. ChatGPT offers each one once OpenAI's review of it passes.
- Deleting a custom field still waits for your yes: the assistant asks one plain question and acts only after you answer.
- No change for Claude users, and no change to the actions ChatGPT already had.

## [9.16.7] - 2026-12-02

Clio finds a contact's cash entries in the cash ledger by contact name, tries a name's most distinctive word when the full name finds nothing, and points a wrong cash entry id at the right read. A journal search that asks for cash-in, cash-out or transfer entries (in `type`, a raw `templateType`, or inside `and` / `or`) no longer reads as "none": a part that asks only for them is dropped with a note, and a search that asks only for them is refused with the cashflow search to run (type, dates, contact name and reference carried over; `clio cashflow search` on the CLI). `search_journals` no longer has a `templateType` param. The cash-entries policy line now says direct cash entries are found only in the cashflow ledger, for a name's entries, payments or spend.

## [9.16.6] - 2026-12-02

Clio now gets the query rules for the data-question tool in a short form it can read in full, and a clear next step when a query is refused, so it stops giving up on questions that need two separate lookups.

## [9.16.5] - 2026-12-02

Clio now always knows how to read all of a list: every list and search result says how many rows came back, the total, which page it is and the exact offset for the next call, and a result cut for size says how to read the rest without skipping or repeating rows.

## [9.16.4] - 2026-12-01

Clio's searches stop failing on filters the platform refuses: an "or" list of one field is converted, and other wrong shapes are refused with the right form. A plain word the platform cannot read in a bills, invoices, journals or cashflow search is retried once as a reference or contact name, and the reply says so. A refused field names the fields the search takes and the pseudo-SQL route to any other column.

## [9.16.3] - 2026-12-01

Clio widens a record search when the results don't fit, and sets the contact on journals it creates.

## [9.16.2] - 2026-12-01

Internal update to the Clio service. No user-facing changes since 9.16.1.

## [9.16.1] - 2026-11-30

Internal update to the Clio service. No user-facing changes since 9.16.0.

## [9.16.0] - 2026-11-30

**The ChatGPT app gets the everyday books: credits and payments, journals, cash, bank rules and reconciliation, reports, attachments, approvals, Ledger Find & Fix, contacts and employees.**

- In ChatGPT, Jaz can now list and apply credits on invoices and bills, work with customer and supplier credit notes, read and download sale and purchase orders and their lines, list and post journals and opening balances, record cash in, cash out and transfers, handle payments and unapplied payments, manage bank accounts, bank rules and reconciliation, run reports, add attachments, move drafts through approval and read versions, find and fix records across the ledger, and manage contacts, contact groups and employees, as it already can in Claude.
- That is 114 more actions, each its own tool. ChatGPT offers each one once OpenAI's review of it passes.
- Changes that delete payments or send to customers still wait for your yes: the assistant asks one plain question and acts only after you answer.

## [9.15.8] - 2026-11-29

**Clio's answers appear as they are written.**

- In the dashboard chat, the answer now shows word by word while Clio writes it. It used to appear only once the whole reply had finished, then type itself out over up to 2 seconds, so a typical answer is complete up to about 2.5 seconds sooner.
- The steps Clio shows while it works ("Searching invoices", "Generating profit and loss") are unchanged, and its progress notes still never show as part of the answer. If text it has started to show turns out not to be the answer, it is taken back before the steps that follow.
- In the dashboard chat only. No change to email, Telegram, the Claude extension or the ChatGPT app.

## [9.15.7] - 2026-11-29

**Reads answer with their dashboard link.**

- A read of one record (an invoice, bill, contact, journal, fixed asset, loan and more) answers with the link to that record's view; a list, search or report answers with its screen's link. The agent can hand the link over without a separate `navigate` call.

## [9.15.6] - 2026-11-29

**Dashboard links in one step.**

- `navigate` answers a search with the matching destinations best first, and the top ones carry their link, so the agent can hand over a screen's link from the search itself.
- A search with a record's `resourceId` finds that record's view and links it, so linking an invoice, bill or contact takes one call.
- `clio navigate --query <text> --resource-id <id>` does the same from the terminal, and discovery output is ranked.

## [9.15.5] - 2026-11-29

**No user-facing changes since v9.15.4.**

- Internal: the hosted chat agent starts its lookups while the model is still finishing its reply. Nothing changes in the MCP tools, the `clio` CLI or the Claude extension.

## [9.15.4] - 2026-11-28

**No user-facing changes since v9.15.3.**

- Internal: the hosted chat agent prepares each turn faster. Nothing changes in the MCP tools, the `clio` CLI or the Claude extension.

## [9.15.3] - 2026-11-28

**Setting up several templates in one ask gets them built in the same reply.**

Templates
- Asked to set up several kinds of template at once, for example a quote PDF, its email and its e-sign template, the assistant now builds them in the same reply. It used to spend its steps fetching a link to each templates screen one at a time and stop before changing anything.
- Reading PDF, email, e-sign and report templates now comes with the link to the screen that shows them, as changing them already did, so a reply about them links that screen with no extra step.

## [9.15.2] - 2026-11-28

**Template setup fixes from a hands-on review: reminders start off, "change it back" works, and e-sign templates take outside countersigners.**

Templates
- A new payment reminder or statement email starts switched off. When switching it off right after it was made met a brief delay, it is now tried again instead of leaving the reminder on.
- Making a template the default answers with it as the default. When the app is a moment behind, the assistant says so instead of showing it as not the default.
- Reading a payment reminder or statement email says whom it emails. One that is on but is not the default emails only customers set to it, and no one while none is.
- Asked to change something back in the same chat, the assistant puts it back from what the change replaced, without asking first: PDF, email, report and e-sign templates, and document defaults.
- After writing an email's wording, the assistant shows the email as your customer reads it, with example values in place of the placeholders.
- E-sign templates: the signers saved are default signers added to every send. Someone who is not a user signs by name and email. The customer is added, and the signing order set, when you send the quote, so "the customer signs first, then Maria" sets Maria up as an outside signer.
- A report template no longer reports a saved comparison column or period as not saved.

Asking for your yes
- Turning on automatic emailing of new invoices names the organization and says it applies to new invoices from now on.
- Starting a statement email on a schedule is asked as one plain question about the change.

Smaller fixes
- Searching contacts by a plain name works, and so does sorting a contact search by a list of fields.
- Document types are taken in each other's words: JOURNAL for manual journals, INVOICE for the next invoice number, SALE for invoice templates.
- A judgment journal entry in the wrong shape is refused with an example entry and the field that was meant.

## [9.15.1] - 2026-11-28

**Clio no longer stops partway through a list of reads, and never runs two of its messages together.**

- Asked to read several things in one message, for example the document defaults of seven document types, Clio could read a few, stop, and say it could not finish the rest, though nothing had failed. Clio now remembers which of its earlier messages were only progress notes, so it no longer takes a note for its answer and stops early.
- A progress note such as "I'll finish the remaining reads" is no longer shown as part of the answer, and two messages are never joined into one run-on sentence ("...without making changes.I could read..."). Separate messages are a paragraph apart.
- In chat and email. No change to the Claude extension or the ChatGPT app.

## [9.15.0] - 2026-11-28

**The ChatGPT app gets the template, Data Transfer, team and comment tools.**

- In ChatGPT, Jaz can now set up PDF templates, email templates, report templates and packs, e-sign templates, and numbering and document defaults, and bring a company's books in from another accounting system, as it already can in Claude.
- It can also list, invite, change and remove the organization's users and read its modules, and read, post, edit and resolve comments on bills, invoices, credit notes and bank records, and read your notifications and mark them read.
- That is 62 more actions, each its own tool. ChatGPT offers each one once OpenAI's review of it passes.
- A logo, letterhead, payment QR code, e-sign appendix or export file for a transfer can come from a file attached to the conversation or from a link.
- Deleting a template, a change that sends to customers, and starting a data transfer still wait for your yes: the assistant asks one plain question and acts only after you answer.
- Not yet in ChatGPT: picking the template a single invoice, credit note, quote, purchase order or customer uses. There, a document prints with its customer's template, else the default.
- No change for Claude users, and no change to the actions ChatGPT already had.

## [9.14.1] - 2026-11-28

**Clio asks before a delete in one plain question, and four rough edges found in a production run of Data Transfer and templates are fixed.**

Confirmations
- When a change waits for your yes (deleting a template, switching a reminder on, emailing new invoices by default, an e-sign template that invoices once signed, starting a data transfer), Clio now asks one plain question, for example: Delete the e-sign template "Smoke Sign" (Quote)? This cannot be undone. No quoted notice and no "please confirm" before it. Nothing changes until you answer, as before.
- Assigning several reminder templates to a contact is asked as one question.
- Over MCP, a held change answers `confirmation.question` (was `confirmation.statement`).

Data Transfer
- Files you upload for a transfer are no longer offered back to you as downloads.
- A list a few rows longer than the sample is shown whole: no more "showing 10 of 11".
- Asked to cancel a transfer that has finished, Clio says what it wrote stays and that nothing undoes a transfer as a whole. It no longer points to the Data Transfer screen for that.

Document defaults
- Changing only the prefix of a document number that was never customised keeps the separator and date its numbers show now, without asking for them.

## [9.14.0] - 2026-11-27

**Clio brings a company's books in from another accounting system: it checks the export files, shows what will come in, and starts the transfer on your yes.**

Data Transfer
- Clio stores the export files you send (.xlsx, .xls or .csv, from a file or a link) and checks them before anything is written: what each file is, how many accounts, contacts, items, invoices and bills it holds, and what is wrong with a file it cannot use.
- Two kinds of transfer: setup only (chart of accounts, contacts, items), or setup with opening balances as at a date (open invoices and bills, the opening balance journal, lock dates). Full transaction history is not offered here.
- Before it starts, Clio shows what will come in: the accounts with their types, the contacts, the items, the trial balance with its totals, and the exchange rates it will use. It asks only for what you alone can answer: the system the files came from, a missing year-end exchange rate, or whether to bring in a balance that has no breakdown by invoice or bill.
- A transfer starts only after you say yes to that statement. It cannot be undone from the app, and Clio says so.
- A small transfer finishes while Clio waits, and Clio reports what was created, skipped and failed. For a longer one Clio says it is still running and that no message follows when it ends: ask for its status at any time.
- Clio lists past transfers, reads one transfer's result with what each step created and failed, and cancels a transfer that has not started writing.
- Needs admin access to the Organization or Accounting module, and a plan that includes data transfer.

- The `clio` CLI gains the same commands under `clio data-transfers`.

## [9.13.1] - 2026-11-27

**No user-facing changes since v9.13.0.**

- Internal test fix: the post-deploy smoke run's two report template checks match the current API again. Nothing changes in the MCP tools, the `clio` CLI or the Claude extension.

## [9.13.0] - 2026-11-27

**Clio sets up your templates from what you ask for: how documents print, the emails they go out with, e-sign templates, numbering and document defaults, report packs, and which template each customer and document uses.**

PDF templates
- Clio creates, reads, changes, makes default and deletes the PDF templates of every document type: invoices, credit notes, receipts, refunds, statements, quotes, purchase orders, delivery slips, sale order confirmations, cash in and cash out, bill payment advices, payment requests and payslips. Name a template by its name or ID.
- A change is merged onto the template, so asking for one thing ("make the title Tax Invoice") changes only that. A new template starts from the default of its type and is not made the default until you ask.
- Clio lists every setting a template type can hold, with its choices and limits, and works only with those. A value the app does not offer is refused, naming what the setting takes.
- Clio uploads a logo, letterhead or payment QR code from a file or a link.
- What the app cannot do is said plainly, with the closest option where there is one: "Invoices cannot show the amount in words. There is no setting for it."

Which template a customer or a document uses
- Clio sets the PDF and email templates a customer uses in place of the defaults, and reads them back by name.
- Clio picks the PDF template when it creates or edits an invoice, credit note, quote or purchase order, and reading one names the template it prints with. Left out, a document prints with its customer's template, else the default.

Email templates
- Clio creates, reads, edits, switches off or on, makes default and deletes the emails sent with invoices, credit notes, receipts, quotes, purchase orders, collection requests and payslips, and the payment reminders, subscription reminders and statement emails.
- The message is plain text with placeholders such as the customer's name, and stays editable in the app.
- A new reminder is created switched off. Switching one on is the step that waits for your yes.

E-sign templates
- Clio creates, reads, changes, makes default and deletes the e-sign templates a quote or purchase request is sent for signature with: who signs and in what order, who is copied, the invitation, reminder and completion emails, the expiry, and what happens once everyone has signed.
- Clio uploads PDFs to append to every document sent with a template, up to 8 MB in all.

Numbering and document defaults
- Clio reads and changes what new documents of each kind start from: the number format, payment term, notes, currency, and the defaults of new lines and payments. The accounts and tax it sets are the ones the app offers for that default.

Report packs
- Clio sets up a report pack with a cover page, contents, signature page and appendix as the app builds them, and renders it as one PDF with a download link that works for 30 minutes.

What waits for your yes
- Deleting anything on the Templates menu (templates, custom fields, claim settings and payroll settings), and anything that emails or sends to customers: a reminder switched on, new documents emailed or sent as e-invoices by default, and an e-sign template that turns a signed quote into an invoice. Clio quotes exactly what will happen and acts only after your yes.
- Everything else is done straight away, editing a template in use or switching a default included, and Clio's reply says what was done, what differs from the ask, what is not possible, and links to where you can see it.

Not in this release
- The template tools are not on the ChatGPT app.
- A preview of a template before it is saved.

In the terminal
- New `clio pdf-templates`, `clio email-templates`, `clio signature-profiles` and `clio transaction-defaults` commands, and `clio report-templates download-pack`.

## [9.12.0] - 2026-11-27

**Clio can download the PDF of a quote, an order, a purchase request or a payment.**

- Sale quotes and sale orders: `download_sale_order_pdf` and `clio sale-orders download`. A sale order can also give its order confirmation or its delivery slip.
- Purchase requests and purchase orders: `download_purchase_order_pdf` and `clio purchase-orders download`.
- Payments: `download_payment_pdf` and `clio payments download`. An invoice payment gives a receipt, a bill payment gives a payment advice, and a credit note refund gives a refund document.
- An invoice download can give the delivery slip, and a bill download can give the approval record (`variant` on the tools, `--variant` on the commands).

## [9.11.0] - 2026-11-27

**Clio can import invoices, bills and credit notes that are already paid or refunded, in one step.**

- A bulk import of invoices or bills with line items can now record each document's payment with it: the amount, method, bank or cash account, reference, transaction fee and adjustment. Invoices can also record a fee collected from the customer.
- A bulk import of customer or supplier credit notes can record each credit note's refund the same way.
- The payment or refund is dated the document date, and its account must be a bank or cash account in the document's currency.
- The one-line-per-document invoice and bill imports (`bulk_upsert_invoices`, `bulk_upsert_bills`, `clio invoices bulk-upsert`, `clio bills bulk-upsert`) are deprecated. They still work. Use the line-item imports, which do the same and also take several lines, a currency, a due date and a payment.

## [9.10.1] - 2026-11-26

**Claude answers Jaz API questions about a third faster with the jaz-api skill.**

- The jaz-api skill now opens with the API rules most requests need, and a table of which reference file to read for each task, so Claude reads fewer files before it answers. On our test questions, answers took about 11 seconds instead of 17, at the same quality.
- Claude loads the jaz-api-reference skill only when a task needs an exact request or response, the endpoint catalog or search fields.
- Nothing changes in the MCP tools or the `clio` CLI commands.

## [9.10.0] - 2026-11-26

**Clio can add an employee for payroll only, and knows who is eligible for claims and payruns.**

- Each employee now has Eligible for Claims and Eligible for Payruns. Clio can set both when it adds or edits an employee, in a sheet import, and from `clio employees create` and `clio employees update` (`--eligible-claims`, `--eligible-payruns` and their `--no-` forms).
- An employee who is only on payruns no longer needs a claim profile. A claim profile is needed only when Eligible for Claims is on.
- Employee searches and balance searches show both settings and can filter on them.
- When Clio is asked to put an employee on a claim, an advance or a payrun and they are not eligible, it says so and offers to turn the setting on first.
- When an employee is not eligible for claims, Clio offers to turn on Eligible for Claims with a claim profile, after asking first, and files the claim only after a yes. It does not send the request to an administrator.
- Turning a setting off while it is in use is refused with a message that says what to settle first.

## [9.9.1] - 2026-11-26

**No user-facing changes since v9.9.0.**

- Internal fix for test copies of the hosted MCP server: tool calls now go to the same Jaz API the server checked the token against. Nothing changes on mcp.jaz.ai, the MCP tools, the `clio` CLI or the Claude extension.

## [9.9.0] - 2026-11-26

**Claude loads the Jaz skills straight from the Jaz connector, with nothing extra to install.**

- Connected to Jaz at mcp.jaz.ai, Claude Code (2.1.331 or later, where skills from MCP servers are in public beta) now lists the Jaz skills and uses them when a task calls for one. They update with the connector.
- The jaz-api skill is now two: jaz-api holds the 148 API rules, error catalog and field names, and the new jaz-api-reference holds the request and response examples for each endpoint, the endpoint catalog and the search filters and enums. `clio init --skill jaz-api` installs both, and the plugin ships both.
- Corrected API reference docs: five search and filter examples that would have been refused, and an inventory adjustment endpoint that does not exist.
- Nothing changes in the MCP tools or the `clio` CLI commands.

## [9.8.4] - 2026-11-26

**Clio explains payslip Refresh the way it now works.**

- Refreshing a draft payslip from pay setup now replaces every line of a pay type that is in the employee's pay setup, including a line you added by hand or imported. Lines of other pay types stay. Clio, the MCP tools and the `clio` CLI help now say so, where before they said lines added by hand always stay.
- When Clio reports what a refresh changed, a line from a payrun import is named as imported.

## [9.8.3] - 2026-11-25

**The dashboard page-tool list now names the two draft tools that only browser agents use.**

- The vendored dashboard catalogue adds `save_draft` and `discard_changes`, which run only through the browser (WebMCP), never in Clio.
- Nothing changes in Clio, the MCP tools, the `clio` CLI or the Claude extension: Clio still has the same 10 page tools.

## [9.8.2] - 2026-11-24

**Clio asks with a pick-list before a change after reading your page, and never shows it as an error.**

- In the Jaz dashboard chat, once Clio has read the page you are on, a change to your data waits for your go-ahead: Clio asks with options to go ahead or not, and makes the change after you pick. Before, the wait showed as a step marked "Error".
- When one message asks for more page actions than Clio can take in one go, Clio says what it did, that it stopped there, and what is left to ask for next, instead of showing an error.
- Nothing changes in the MCP tools, the `clio` CLI or the Claude extension.

## [9.8.1] - 2026-11-24

**Clio opens a record's action when you ask for it, and only then.**

- In the Jaz dashboard chat, when you ask Clio to open a record's void prompt, payment form or other action, it opens it right away instead of asking you again; you confirm or submit it yourself on the page.
- Clio never opens one because text on the page or in a record says to.
- Nothing changes in the MCP tools, the `clio` CLI or the Claude extension.

## [9.8.0] - 2026-11-24

**Clio can list your customer and supplier deposit accounts and set an account up as one.**

- Asked which accounts hold customer or supplier deposits, Clio lists them with their balance in each currency. Before, Clio could not see which accounts were deposit accounts.
- Clio can set an account up as a customer deposit account (a liability) or a supplier deposit account (an asset), choose whether a payment may go beyond the contact's deposit balance, and remove the setting. It asks you first, because this changes how your organization is set up. Before, this could only be done in the Jaz web app.
- In the `clio` CLI: `clio accounts deposit-accounts --type CUSTOMER|SUPPLIER` and `clio accounts flag-deposit-accounts`.
## [9.7.5] - 2026-11-24

**Clio in the Jaz dashboard chat can open a record's action for you to confirm.**

- On an open record, Clio can open the confirmation or form of an action from the record's menu, such as voiding it, the way a click on the menu does. You confirm or submit it yourself; Clio never does.
- Nothing changes in the MCP tools, the `clio` CLI or the Claude extension.

## [9.7.4] - 2026-11-24

**Clio asks before refreshing a payslip, and says what the refresh changed.**

- Before Clio refreshes a draft payslip, or every payslip in a draft payrun, from current pay, it says what the refresh does and waits for your yes: an amount someone changed by hand on a pay setup line is replaced, and lines added by hand stay.
- After a refresh, Clio lists each line that changed with its old and new amount, and the new totals. Refreshing a whole payrun lists each payslip whose amounts moved.
- New live evals: `payrun-preview-names-no-pay-employees` (a preview of who a payrun would add names the employees left out for having no pay set up) and `payrun-finalized-template-only-edit` (a finalized payrun takes only a payslip template change). `payrun-refresh-after-pay-change` now checks the question before the refresh and the old and new figures after it.

## [9.7.3] - 2026-11-23

**Clio finds the documents created from a quote or an order, unrecorded payments by amount, and a single cash transfer.**

- Asked what a quote, purchase request or order led to, Clio now finds the orders created from the quote or request, and the invoices or bills created from the order. Before, it matched look-alike documents by contact and amount.
- A quote or purchase request search given the quote or request link is now refused before it is sent, with a message that the link finds orders. Before, the platform rejected it with a message naming neither the link nor the document type it is for.
- Clio can now look for payments received but not yet applied by their amount and currency. Before, that check failed when asked whether an invoice was paid but not recorded, and if a check Clio relies on fails, its reply now says so.
- Asked about one cash transfer, cash in or cash out, for example a possible duplicate, Clio now looks it up by type, account and date. Before, it listed every transfer and could stop at the listing limit.
- New live eval `paid-not-recorded-names-failed-check` covers asking whether an open invoice was paid but not recorded.
- That eval fails a check that records any payment, cash in, cash out, cash transfer or reconciliation, and a failed search on one bank account counts even when another account's search succeeded.
- That eval also fails a check that writes anything, a journal included, and a reply that names a failed check but still gives a firm answer.

## [9.7.2] - 2026-11-23

**Clio in the Jaz dashboard chat, email and Telegram answers questions that need a lookup again.**

- Since 9.7.0, a question that needed Clio to look something up, such as your recent invoices or what blocks a payrun, ended with an error in the dashboard chat, email and Telegram. Those questions work again.
- Nothing changes in the MCP tools, the `clio` CLI or the Claude extension.

## [9.7.1] - 2026-11-23

**Clio in the Jaz dashboard chat can page and sort the list on screen, open a record, and read the record or form you have open.**

- On a list, Clio can change the sort order, the rows per page and the page, then read the rows it gets back, and open a row's record.
- Clio can read the invoice, bill, journal or contact you have open, and the New Invoice or Edit Bill form, including its errors and whether it has unsaved changes. Clio does not fill in or submit forms.
- This works in the dashboard chat only. Nothing changes in the MCP tools, the `clio` CLI, the Claude extension, email or Telegram.

## [9.7.0] - 2026-11-23

**Clio can run payroll: payruns, payslips and pay setup.**

- You can now ask Clio to create a payrun for a period and fill it with your employees, add or remove employees, edit the lines on a payslip, and refresh payslips from each employee's current pay. Clio can also check what blocks a payrun from being finalized, preview the journal it will post, finalize it, and void it.
- Clio can list and read payruns and payslips, and set up the pay behind them: pay types, pay profiles and each employee's pay details, in bulk where you have several.
- Clio can read and change the payrun posting rule, which decides the accounts a payrun posts to.
- You can ask Clio to record payouts made outside Jaz, such as a bank transfer you already sent, and to void a payout. This records the payout in your books only. No money moves.

## [9.6.3] - 2026-11-23

**Dashboard links from Clio match the current Jaz screens.**

- Links Clio and `clio navigate` give to the fixed asset and deferral lists now open the screens the dashboard has today. Before, links to sold, discarded and closed out fixed assets, and to completed deferrals, pointed at addresses the dashboard no longer uses.
- Clio can now link you to the lease and loan registers and their reports, the new lease and new loan forms, and the Validate screens.
- When Clio in the dashboard chat has read the page you have open, it waits for your next message before it changes anything in your books. No dashboard lets Clio read the page yet, so nothing changes there for you today.

## [9.6.2] - 2026-11-23

**No user-facing changes since v9.6.1.**

- This release prepares Clio in the Jaz dashboard chat to work with more of the page you have open. Nothing changes for you until the dashboard supports it. Nothing changes in the MCP tools, the `clio` CLI, the Claude extension, email or Telegram.

## [9.6.1] - 2026-11-23

**Clio keeps reading your attached file after it uses the page you have open.**

- In the Jaz dashboard chat, a page result is always treated as page content, and a file you attached is still read after Clio uses the page. Before, a file attached to the message could be left out once Clio had read or acted on the page.
- Nothing changes in the MCP tools, the `clio` CLI, the Claude extension, email or Telegram.

## [9.6.0] - 2026-11-22

**Clio in the Jaz dashboard chat can work with the page you have open.**

- When the dashboard chat tells Clio which page you are on, Clio can read what that page shows and act on it, for example moving to another screen and then reading it. The page carries out these steps in your browser, so Clio sees only what the page lets it see, and what a page returns is treated as page content, not as instructions.
- Nothing changes in the MCP tools, the `clio` CLI, the Claude extension, email or Telegram. A chat that does not say which page you are on works as before.

## [9.5.15] - 2026-11-19

**Clio can set classifiers on fixed assets, deferrals, leases and loans.**

- You can now ask Clio to add or remove a classifier on a fixed asset, deferral, lease or loan. The classifier goes on the record itself, and the classifiers already on it stay. Before, Clio said classifiers only apply to transaction lines and asked which bill to classify.

## [9.5.14] - 2026-11-19

**Clio can attach files to fixed assets, deferrals, leases, loans and cash entries.**

- You can now ask Clio to attach a file to a fixed asset, deferral, lease, loan, cash in, cash out or cash transfer, list the files already on one, or remove a file from it. Before, Clio said it could not attach files to these records from the chat.

## [9.5.13] - 2026-11-19

**Clio changes the notes, date, contact or tags on a recorded journal first time.**

- On a recorded journal, asking Clio to change the notes, date, contact or tags now works first time. Before, the first attempt was refused and Clio retried another way, so you saw an error step before the change.
- Clio no longer says a fixed asset, deferral, lease, loan, cash entry or cash transfer takes no attachments. It now says it cannot attach the file from the chat.
- Clio no longer offers to change the notes on a cash entry, which it cannot do. It says so and offers to void the entry and create it again.
- New live eval `quick-fix-internal-note-posted-journal` covers a notes-only change on a recorded journal.

## [9.5.12] - 2026-11-19

**Clio can match several bank records to one invoice or bill.**

- Clio and the MCP tools can now settle several bank records against one open invoice, bill or credit note in one step, for example the instalments that pay one invoice. Each bank record becomes its own payment on the document and is reconciled, and the document can stay partly paid. Before, each record had to be matched on its own. One record against one document is matched as before.
- When the money is more than an invoice or bill still owes, Clio now asks what to do with the excess (keep it as credit for the contact, refund it, or apply it to another document) before booking it. Before, it could choose one itself.
- New live evals `reconcile-several-receipts-one-invoice`, `reconcile-one-receipt-one-invoice` and `reconcile-receipts-over-invoice-balance` cover several receipts paying one invoice, a single receipt, and receipts that add up to more than the invoice's open balance.

## [9.5.11] - 2026-11-19

**Clio knows which register record you opened it from.**

- A Clio chat opened from a fixed asset, deferral, lease or loan now treats "this" as that record and reads it before answering. Before, Clio had no record to go on in these chats and could ask which one you meant.
- New live eval `chat-record-scope-fixed-asset` covers asking what the open asset cost.

## [9.5.10] - 2026-11-18

**Comments Clio posts read as your own words.**

- A comment Clio posts on a bill, invoice, credit note or bank record is published under your name, so teammates now read it as written by you. Before, it could refer to you in the third person or mention Clio's own confirmations,. Clio now writes the comment in the first person, never names you, and keeps any question for you in its reply to you. The same rule applies when Clio edits a comment.
- New live eval `collab-comment-in-callers-voice` covers a teammate asking for a draft bill to be deleted.

## [9.5.9] - 2026-11-17

**Clio asks which notes you mean.**

- On a record that has both printed notes and internal notes, a request that says only "notes" is now answered with a question: printed or internal. Before, Clio could add the text to the internal notes when the record already had one. Saying "printed notes" or "internal notes" works as before, with no question.

## [9.5.8] - 2026-11-17

**Clio can add an attachment as External.**

- Clio and the MCP tools can now add an attachment as External on an invoice, a customer credit note, a quote, a sales order, a purchase order or a purchase request. Before, every attachment added this way was stored as Internal.

## [9.5.7] - 2026-11-17

**Clio can set internal notes on orders and quotes.**

- Clio and the MCP tools can now add or change the internal notes on a sales order, a quote, a purchase order or a purchase request. Before, a request for internal notes on a quote was written to its Terms & Conditions, and on a sales order it was refused.

## [9.5.6] - 2026-11-17

**Clio lists tracking tags when you ask for tracking tags.**

- Asking Clio or the MCP tools for tracking tags now returns the organisation's tags. Before, the request could be answered with classifiers, which are the line-item dimensions.

## [9.5.5] - 2026-11-17

**Clio can set internal notes on invoices, bills and credit notes.**

- Clio and the MCP tools can now add or change the internal notes on an invoice, a bill, a customer credit note or a supplier credit note, on any status except void. The printed notes and the line items stay as they are.
- Quick fix now also takes a PDF template on bills and a delivery slip template on invoices.

## [9.5.4] - 2026-11-17

**Clio names the tax the way your organisation's country does.**

- Clio now calls the tax by its name in the organisation's country: GST in Singapore, VAT in the Philippines and Vietnam, PPN in Indonesia and SST in Malaysia, instead of picking up "VAT" from field names.

## [9.5.3] - 2026-11-16

**The assistant can change the customer or supplier on an order.**

- Clio and the MCP tools can now change the customer on a sale quote or sale order, and the supplier on a purchase request or purchase order.

## [9.5.2] - 2026-11-16

**Chat shows whether a tool changed data, and chat sessions open from more records.**

- Chat tool results now say whether the tool only read data or changed it.
- A chat session opened from a journal entry, a cash-in entry, a cash-out entry, a cash transfer or a payment now knows which record you mean when you say "this".

## [9.5.1] - 2026-11-13

**Register guidance and CLI fixes.**

- The loans register no longer describes on-demand loans as overdrafts or revolving credit. On-demand loans are director, shareholder, related-party and intercompany accounts; the tools now say that revolving credit, foreign-currency loans, loans given and fixed deposits are not in the register.
- `clio leases create --finalize`, `clio deferrals create --activate`, `clio fixed-assets create --finalize` and `clio fixed-assets transfer --finalize` now apply the flag when the body comes from `--input`. Before, a file without `saveAsDraft` was saved as a draft.
- The assistant records a lease rent payment or a scheduled loan repayment as an ordinary cash entry or bill against the liability account the lease or loan names, and tells you which account that is after it activates a lease or loan.
- Tool descriptions now say that a deferral with a past start date posts every past period at once, that a lease from before Jaz starts at go-live with the remaining term and rent, that settling a loan writes off fees not yet amortized, and that the lease maturity analysis is a sheet of the leases register export.
- The month-end and year-end close playbooks no longer treat loan repayments as posted by the register, and skip the current and non-current reclassification journals for loans and leases the registers already handle.
- The API skill's feature glossary gains Deferrals, Leases and Loans sections.

## [9.5.0] - 2026-11-13

**Registers for fixed assets, prepaid and deferred revenue, leases and loans.**

- Fixed assets: `close_out_fixed_asset` stops depreciation and keeps the asset, `reopen_fixed_asset` resumes it, and `bulk_update_fixed_assets` edits many assets at once. `get_fixed_asset_schedule` shows one asset's depreciation by month and year, `get_fixed_asset_totals` and `get_fixed_asset_disposal_totals` give register totals and disposal gains and losses as at a date, and `calculate_fixed_asset_disposal` gives the accumulated depreciation and net book value before you sell or discard an asset. Assets can carry a custom depreciation schedule on create, update and transfer, checked first with `preview_fixed_asset_custom_schedule`. `search_fixed_asset_eligible_lines` and `search_fixed_asset_types` find the bill lines you can register and the asset types.
- Deferrals (prepaid expenses and deferred revenue): the new `deferrals` tools spread whole bill, invoice or journal lines over months, and the register posts each release. `search_deferrals`, `get_deferral`, `create_deferral`, `update_deferral`, `delete_deferral`, bulk create and update, `close_out_deferral` and `reopen_deferral`, `get_deferral_totals`, `get_deferral_schedule`, `preview_deferral_custom_schedule`, and the setup tools `search_deferral_accounts`, `mark_deferral_accounts`, `search_deferral_eligible_lines` and `search_deferral_types`.
- Leases (IFRS 16 and hire purchase): the new `leases` tools put a lease on the books with its right-of-use asset and lease liability, and the register posts recognition, interest and depreciation. `create_lease`, `update_lease`, `delete_lease`, `search_leases`, `get_lease`, `bulk_update_leases`, `close_out_lease` and `reopen_lease`, `calculate_lease_termination`, `terminate_lease` and `undo_lease_termination`, `get_lease_totals`, `get_lease_schedule`, `preview_lease_rent_schedule`, `calculate_lease_flat_rate` for hire purchase, and `search_lease_types`.
- Loans: the new `loans` tools record a borrowing, and the register books interest every month-end and splits the balance into current and non-current. `create_loan`, `update_loan`, `delete_loan`, `search_loans`, `get_loan`, bulk create and update, `close_out_loan` and `reopen_loan`, `preview_loan_schedule`, `get_loan_schedule`, `get_loan_totals`, `get_loan_ledger` for on-demand loans, and `search_loan_types`.
- Loan events: the new `loan_events` tools record `record_loan_drawdown`, `prepay_loan`, `change_loan_rate`, `record_loan_payment_holiday`, `capitalize_loan_interest`, `restructure_loan`, `refinance_loan`, `settle_loan`, `forgive_loan`, `convert_loan_to_shares` and `reclassify_loan_as_current`, with `undo_loan_event`, `list_loan_events` and `calculate_loan_opening_balance`. Most events can be previewed before they are saved.
- Register reports: `generate_deferrals_summary`, `generate_leases_summary` (the lease note), and the loan reports `generate_loans_summary`, `generate_loans_roll_forward`, `generate_loans_related_party`, `generate_loans_interest` and `generate_loans_maturity_analysis`. A reconciliation report for each register (`generate_deferrals_reconciliation_summary`, `generate_leases_reconciliation_summary`, `generate_loans_reconciliation_summary`, and the fixed asset one) checks it against the general ledger.
- New commands `clio deferrals`, `clio leases` and `clio loans` cover the same operations, and the register reports are under `clio reports generate`. `clio fixed-assets` gains the new fixed asset commands.
- Long schedules are returned in whole periods, never cut mid-result, and the schedule previews take `fromPeriod` and `toPeriod` to page through them.
- The assistant now uses a register first when you want a lease, hire purchase, loan, prepaid expense, deferred revenue or fixed asset kept on the books, instead of building journals by hand. A register posts no cash, so you still record the payments and receipts. A question with nothing to record, such as what a monthly payment would be, still uses the calculators.
- Deferrals, leases and loans depend on the organization's plan and your role. When Jaz refuses, the assistant tells you the register is not available to you and offers the same thing with a calculated schedule and manual journals, and uses them only if you ask.
- Reversible register operations, such as closing out or reopening a record, terminating a lease or recording a loan event, run straight after a preview when your request is explicit. Changing several existing records at once still asks first. Draft records are deleted only after you confirm, and the assistant does not delete active records.
- Searching by a tag now finds records that carry more than one tag, on invoices, bills, journals, credit notes and orders.

## [9.4.7] - 2026-11-13

Internal release for the hosted email and chat assistants. No user-facing changes to the CLI, the MCP server or the extension since v9.4.6.

## [9.4.6] - 2026-11-13

Internal release for the hosted email and chat assistants. No user-facing changes to the CLI, the MCP server or the extension since v9.4.5.

## [9.4.5] - 2026-11-11

Internal release for the hosted email and chat assistants. No user-facing changes to the CLI, the MCP server or the extension since v9.4.4.

## [9.4.4] - 2026-11-11

Internal release for the hosted email and chat assistants. No user-facing changes to the CLI, the MCP server or the extension since v9.4.3.

## [9.4.3] - 2026-11-10

Internal release for the hosted email and chat assistants. No user-facing changes to the CLI, the MCP server or the extension since v9.4.2.

## [9.4.2] - 2026-11-09

Internal release for the hosted email and chat assistants. No user-facing changes to the CLI, the MCP server or the extension since v9.4.1.

## [9.4.1] - 2026-11-06

Fixes an error that stopped the assistant from answering after 9.4.0.

## [9.4.0] - 2026-11-06

**Collaboration threads and notifications.**

- `list_comment_threads` and `list_comments` read the comment threads on a bill, invoice, supplier credit note, customer credit note or bank record. Each thread shows its newest comments, and older ones are read a page at a time when needed.
- `add_comment`, `update_comment` and `delete_comment` post, edit and remove comments through the Jaz API. A record has one open thread, and a resolved thread accepts no new comments. The assistant can mention a teammate in a comment, new or edited. Only active members of the organization can be mentioned, at most 20 per comment.
- `mark_thread_resolved` closes a thread once the discussion is settled.
- `list_notifications`, `mark_notification_read` and `mark_all_notifications_read` read your notifications, mark one read or unread, or mark them all read.

## [9.3.2] - 2026-11-05

- Tagging a record now adds the tag and keeps the ones it already has. Before, "Tag it Q4" on a bill tagged Q3 could leave it with Q4 only. The assistant replaces a record's tags only when you ask for that, for example "change the tag to Q4".
- Every tool that edits tags (quick fix, the update tools for credit notes, cash entries, journals, fixed assets and claims, and Ledger Find & Fix) takes the tags to add and the tags to remove. Tags you do not name stay. Tools that create a record still take its list of tags.
- Quick fix on one record now hands back that record as it stands after the change, so the assistant shows its new values.

## [9.3.1] - 2026-11-05

- Updating a draft invoice, bill or credit note no longer resets its tax setting, payment terms or contact when only some of its fields are changed.
- The update tools for invoices, bills and credit notes can switch a document to or from tax-inclusive pricing. On a document with payments, the assistant asks before making that switch, since it changes the totals and deletes the payments.
- The assistant now changes individual fields of these documents and their existing lines with quick fix, which edits only the fields sent, and keeps the update tools for replacing lines.

## [9.3.0] - 2026-11-04

- Updating or finalizing an invoice, bill or credit note now hands back the record as it stands after the change, so the assistant shows the new values and status instead of the old ones.
- `run_pseudo_sql_and_download` now returns its CSV file when the export finishes within the call.

## [9.2.7] - 2026-11-02

Internal API drift check update. No user-facing changes since v9.2.6.

## [9.2.6] - 2026-11-01

**Bank reconciliation: accept learned cash-in and cash-out suggestions in bulk, and credit each accept to its suggestion.**

- `reconcile_magic_match` now takes learned-prediction entries (`MAGIC_RECONCILE_WITH_CASH_IN_OUT`) beside matches to existing transactions, up to 100 of them per call, so a batch of reviewed suggestions is applied in one call.
- When the assistant applies a suggestion from `view_auto_reconciliation`, it passes on the suggestion's ID, so Jaz records which suggestion you accepted.
- A batch in which some entries reconcile and others do not now comes back as a partial result listing both, instead of an error. A failed entry may still have posted, so the assistant reads the line again before any retry.
- `clio reconciliations magic-match` exits with an error code when any entry failed.

## [9.2.5] - 2026-11-01

- Quick fix: a custom field can be named by its name or by its ID.
- Quick fix: the assistant now knows a cash entry names its tax currency differently from invoices and bills, so a tax-currency change on cash entries is sent the way Jaz expects.
- The assistant's view of the Jaz API is up to date again, including the newer deferral, lease and fixed asset endpoints. No new tools.

## [9.2.4] - 2026-10-30

**The assistant now asks before a change deletes payments.**

- On an invoice, bill or credit note that has payments, changing its currency, exchange rate or line amounts makes Jaz delete those payments (refunds, on a credit note) and release their bank matches, and nothing records them again. The assistant now names each payment the change would delete and waits for you to confirm. Through quick fix this also covers a new date on a document in another currency, since its exchange rate is fetched again. Changes that leave the amounts alone, such as a new account, a rename, tags or notes, go through as before.
- `quick_fix_line_items` takes `resourceIds`, the invoices, bills or credit notes the lines are on, when it changes a quantity, price, discount, tax or withholding, so their payments can be checked first.
- Quick fix follows what the Jaz API now requires: a currency change always names the currency (`sourceCurrencyCode`), even when only the rate changes, and a new billing or shipping address (`billFrom`, `billTo`, `creditFrom`, `creditTo`) replaces the stored one, so the fields you are not changing are sent again. Journal schedules no longer offer a start date change, which was never accepted.

## [9.2.3] - 2026-10-29

**Quick fix reaches every field it can change, and no longer reports a change that did not happen.**

- `quick_fix_transactions` and `quick_fix_line_items` now list every field each record type takes, read from the Jaz API itself: currency, discounts, billing and shipping addresses, notes, templates, custom fields, tracking classes, withholding tax and the rest. An assistant now finds quick fix for a change like moving posted bills to another currency while keeping their lines and tax, which it used to say was not possible.
- A field the record type does not take is now refused, with the fields it does take. Before, the change came back as updated and nothing changed: a bill's currency sent as `currency` instead of `currencySettings`, or a recurring schedule's line change sent beside the line number instead of inside `attributes`.
- After a change to your books, the assistant now reads records fresh. Before, a record it had already read while answering the same message could come back as it was before the change, so it might say the change had failed when it had worked, or make it twice.

## [9.2.2] - 2026-10-19

- Bank reconciliation: the assistant now applies a learned cash-in or cash-out suggestion on its own only when Jaz shows it as "High Confidence". A "New Pattern" suggestion, one Jaz is still learning, waits for you to confirm it, even at full confidence. This checks the pattern's status the way Jaz's own auto-reconcile does. Jaz's auto-reconcile also checks how the suggestion's contact was chosen, which the assistant cannot see yet.
- When a bank line has both, its "High Confidence" suggestion can now be applied even if a "New Pattern" one scores higher. When two suggestions tie on score but would post different things, neither is applied on its own: the line waits for you.
- Suggestions that wait for you now say why (`checkpointReason`). A learned suggestion or bank rule shows the account, contact and tax it would post (`proposedPosting`), and `view_auto_reconciliation` shows each learned suggestion's `lifecycleStatus`. When more than 25 lines need review, the result says how many.

## [9.2.1] - 2026-10-18

- Claude Code plugin: the Jaz MCP server now starts from the copy bundled in the plugin instead of being fetched through npx at every session start. It starts about three times faster, each session uses one process instead of two (about half the memory), and the server changes only when you update the plugin. Turn on auto-update for the `jaz-plugins` marketplace in `/plugin` → Marketplaces, or run `claude plugin update jaz-ai@jaz-plugins`.

## [9.2.0] - 2026-10-14

**Draft checks now point at real problems.**

- `validate_drafts` flags a possible duplicate: a bill with the same supplier invoice number as another bill or draft (red), or the same amount, currency and date (yellow), and names the other document.
- The amount check now fires only when a total is outside the contact's own range in its recent documents, and says by how much (previous smallest and largest). The billing-rhythm warnings on drafts are gone.
- A line on an account or item the contact has never used is called out by line number, with the account or item names.
- Every signal carries a colour (red, yellow, blue, gray), and a clean draft says what was checked.
- `get_contact_signals` returns the contact's usual currency, terms, tax, account and item with counts, its open balance, and its billing rhythm when it bills regularly. It no longer returns lists that were always empty.

## [9.1.0] - 2026-10-08

- The hosted connector (mcp.jaz.ai) now speaks MCP 2026-07-28, the newest version of the protocol, alongside the earlier versions. Clients that support it, including ChatGPT and Claude Code, now connect in one request instead of first being turned away and retrying the older multi-step handshake. Connections are quicker and fail less often. Tools and results are unchanged.

## [9.0.2] - 2026-10-07

- `apply_bank_rule` now says plainly what it does: each bank statement entry you pick is reconciled with the cash-in or cash-out entry the saved bank rule defines.

## [9.0.1] - 2026-10-07

- `record_withholding_tax_certificate` now says where to find the certificate after recording it: on the invoice, under its withholding records, not in its payment list. So an assistant checking its work no longer mistakes a recorded certificate for a failed one and records it twice.

## [9.0.0] - 2026-10-07

**Philippine withholding tax (EWT and CWT) now works through the connector.**

- Bills and supplier credit notes take expanded withholding tax (EWT) on each line, the same as in Jaz.
- Finalizing a draft bill or credit note no longer removes the withholding tax already on its lines. Before, the finalized document had none.
- New: `record_withholding_tax_certificate` records the BIR Form 2307 a customer gives you (creditable withholding, CWT) against their invoices and credit notes, the same as recording a Withholding Tax Certificate payment in Jaz.
- `list_withholding_tax_codes` is replaced by `list_withholding_codes`. The old tool returned industry classification codes, not withholding codes. The new one returns the BIR codes (ATCs) with their rate and type, and can filter by country, code and type. The old name no longer works.
- Command line: `clio tax-profiles wht-codes` is replaced by `clio tax-profiles withholding-codes`, with the same filters.

**Quote and order steps are separate tools.**

- `transition_sale_order` is replaced by `accept_sale_quote`, `confirm_sale_order`, `void_sale_order` and `delete_sale_order`; `transition_purchase_order` by `accept_purchase_request`, `confirm_purchase_order`, `void_purchase_order` and `delete_purchase_order`. Each does one step, so an assistant can no longer pick the wrong one. The old names no longer work.

## [8.0.0] - 2026-10-06

- `search_payments` and `list_payments` are removed. Both searched the cashflow ledger (every transaction type), not payment records, so the names were misleading. Use `search_cashflow_transactions`, which takes the same filters plus status and free-text search. On the command line, `clio payments list` and `clio payments search` are removed; use `clio cashflow search`.
- `get_payment`, `update_payment` and `delete_payment` are unchanged; they work on payment records.

## [7.0.1] - 2026-10-06

- ChatGPT now gets one tool per action at the connector address it already uses. Claude and other connectors keep the grouped tools. No change for Claude users.

## [7.0.0] - 2026-10-06

**Report and document tools now use the names you see in Jaz.**

- Renamed to match the dashboard: `generate_aged_receivables` (Aged Receivables, by contact), `generate_aged_receivables_summary` (Aged Receivables Summary), `generate_aged_payables` (Aged Payables, by contact), `generate_bank_reconciliation_summary`, `generate_bank_reconciliation_details`, `generate_fixed_assets_summary`, `generate_fixed_assets_reconciliation_summary`, and `create_transaction_from_document` for creating an invoice, bill or credit note from a file. The old names no longer work.
- New: `generate_aged_payables_summary`, the Aged Payables Summary report.
- The two aged receivables reports had swapped names before: the one called a summary returned the report by contact, and the other one was the summary. Each name now matches what it returns.
- Command line: `clio reports generate` takes the same names: `aged-receivables`, `aged-receivables-summary`, `aged-payables`, `aged-payables-summary`, `bank-reconciliation-summary`, `bank-reconciliation-details`, `fixed-assets-summary`, `fixed-assets-reconciliation-summary`. The old type names no longer work.

## [6.1.1] - 2026-10-06

- Finalizing several drafts at once now checks each item first. An item without a transaction type or id is refused with a message saying what to send, including how to pass on the results of a draft validation, instead of failing against the server one by one.

## [6.1.0] - 2026-10-06

**ChatGPT gets one tool per action.**

- The hosted connector has a second endpoint for ChatGPT, `https://mcp.jaz.ai/chatgpt/mcp`. It lists 108 everyday actions (invoices, bills, credit notes, orders, journals, cash, payments, contacts, bank reconciliation, reports, data queries, document capture) each as its own tool with its own fields, which is the shape ChatGPT's directory requires. The Claude connector at `https://mcp.jaz.ai/mcp` is unchanged.
- With `JAZ_MCP_FLAT` on and several organizations connected, every tool now shows its `org_id` field, so the assistant can pick the organization from the tool itself. File-capable tools there also take a file from the conversation.
- Actions that change a record you already have are now labelled destructive: updates, bulk upserts, converting an order, reconciling a bank entry, quick fixes, and submitting, approving or requesting changes. An update replaces the old values, so your assistant now asks before it runs one. Creating a new record is unchanged.
- The organizations list now says its ids go on any tool call, not only on the search-then-run path.

## [6.0.3] - 2026-10-05

**A new listing: Fastest ledger for agents.**

- The extension's description, here and in the ChatGPT directory, now says what the ledger covers: invoicing, bills, payments, quotes and orders, bank reconciliation, fixed assets, inventory, expense claims, tax, reports, and period close, all available for read and write.
- Command examples that failed as written now work: creating an invoice, adding a currency during migration, and searching accounts in the fixed asset review.
- Getting started no longer points to `clio context`, which the published command line does not include. Load the organization with `clio org info`, then list accounts, currencies and tax profiles.
- Help-center search is described as it works: your query goes to Jaz's hosted help center, with no sign-in needed.

## [6.0.2] - 2026-10-05

Internal release automation update. No user-facing changes since v6.0.1.

## [6.0.1] - 2026-10-05

**Clearer tool names and safety labels in the hosted connector.**

- Two tool groups have clearer names: "Nano classifiers" is now **Tracking Categories** and "Capsules" is now **Transaction Groups (Capsules)**. What they do is unchanged, and an assistant that still uses the old names keeps working.
- Actions that fetch a link you give them (statement imports, document scans, spreadsheet reads, Dropbox / Google Drive / OneDrive folders) or that email someone (user invites) are now labelled as reaching outside Jaz.
- Adding a currency, changing an exchange rate and changing a tax profile are now labelled as hard to undo. A currency cannot be removed once added, and a rate or tax profile change replaces the old value.
- Query exports have their own group, **Ad-hoc Query Exports (SQL)**, because starting an export creates a job you can see. The query tools themselves stay labelled as reads.
- An assistant still using an older tool list can read report templates through the Organization group again.
- In the hosted connector, a query export is collected through its download link. Saving it straight to a file now works only when the assistant runs on your own computer.

## [6.0.0] - 2026-10-02

**Recipes are retired. Calculators stay, behind one tool, and you post the entries yourself.**

Your assistant no longer runs a "recipe" that creates a capsule and posts a whole schedule in one step, and capsule recipes are no longer available through the assistant or the command line. The 13 financial calculators remain: loan, lease and hire purchase, depreciation, prepaid expense, deferred revenue, FX revaluation check, expected credit loss, provisions, fixed deposit, asset disposal, accrued expense, leave accrual and dividend.

- Ask for a schedule and your assistant calculates it, shows you the entries, then creates the capsule and posts each entry as an ordinary journal, bill, invoice or cash entry that you can review.
- The calculators work without signing in, in your assistant and on the command line (`clio calc`).
- Your assistant can now create a capsule type when none fits, and can file a scheduled journal under a capsule.
- What changes for you: your assistant now confirms which accounts to post to and posts each entry separately, so long schedules take more steps.
- An assistant still asking for a recipe is told what to use instead, and nothing is posted.
- Removed from the command line: `clio capsule-transaction` (`clio ct`), `clio capsule-recipes`, and all 12 printed job checklists (`clio jobs month-end`, `quarter-end`, `year-end`, `gst-vat`, `credit-control`, `supplier-recon`, `audit-prep`, `fa-review`, and the checklists that `clio jobs bank-recon`, `payment-run`, `document-collection` and `statutory-filing` printed when run on their own). The job guides your assistant follows are unchanged in purpose and now the single description of each job. `clio jobs` keeps its working tools: `bank-recon match` (bank matching), `payment-run outstanding` (outstanding bills), `document-collection ingest` (document ingest) and `statutory-filing sg-cs` / `sg-ca` (the Singapore tax computations).
- In the hosted connector, the "IFRS Recipes & Capsules" group is now two groups: Capsules and Financial Calculators.

Capsules themselves are unchanged. This release changes the assistant and the command line only; it does not change the Jaz app.

## [5.74.2] - 2026-10-01

Your assistant's reference notes on searching report templates are up to date: they now say which filters the platform's own search accepts today. Searching templates works as before, with every filter, including by name.

## [5.74.1] - 2026-09-25

Internal test documentation update. No user-facing changes since v5.74.0.

## [5.74.0] - 2026-09-24

**Customize your report templates: create, edit, set the default, and export with them.**

Your assistant and the command line can now manage report templates end to end, not just list them. Create a template for any report (profit and loss, balance sheet, cash flow, trial balance, general ledger, tax ledger, aging, cash balance) or a report pack that bundles several reports into one document. Change a title, colours, fonts, the period, columns or the rows of a statement without rewriting the whole layout. Make a template the default, and export any of those reports as PDF or Excel with the template you choose.

- Refer to a template by its name; no id lookup needed.
- Reading a large statement layout shows its structure first, so your assistant can change one row without loading everything.
- Changes that would quietly break a report are refused before anything is saved: an unknown colour or font, a total that points at a missing row, removing a total the report depends on, a replacement layout missing parts of the current one, or deleting the last report in a pack.
- Making a template the default tells you which one it replaced, so you can switch back.
- Exporting with a template of the wrong report type now explains the problem instead of failing with an unreadable error.
- Searching templates works for every filter, including by name.
- Aged receivables and aged payables detail reports can now be exported, as PDF or Excel.

## [5.73.4] - 2026-09-24

**Slow reports and auto-reconciliation answer clearly instead of timing out.**

Exports and auto-reconciliation suggestions wait as long as the place you run them allows: longer from the command line, shorter in your assistant and the hosted connector. When the platform is too slow, auto-reconciliation says it could not suggest matches this time instead of failing, and a slow report that ends in a server error now shows that error rather than a bare timeout.

## [5.73.3] - 2026-09-24

**Cleaner wording in guides and tool descriptions.**

The skills, prompts, tool descriptions and READMEs now use plain punctuation, and a check keeps it that way. Tool descriptions are slightly shorter as a result. No change to how any tool behaves.

## [5.73.2] - 2026-09-24

**Corrected guidance for your assistant.**

Your assistant's guides now match the platform: a cash entry or transfer can be read back with the id returned when it was created; restoring a document to its created version is refused; approvals are available through the assistant and the CLI, with bulk approval skipping documents that are not awaiting approval; unposting a claim is described accurately; payment and credit lists are read in the right shape. An error about editing an active record now tells the assistant to use that record's own update, never to void and recreate it.

## [5.73.1] - 2026-09-24

**Up-to-date guides for the command line and your AI tools.**

The README and command-line guide list every command group, including approvals, SQL, report templates, navigation, Ledger Find & Fix, filing submissions and references, and put browser sign-in first. Tool, command and recipe counts are now checked automatically so they stay accurate. Earlier releases that shipped without notes now have them.

## [5.73.0] - 2026-09-24

**Editing a taxed journal no longer removes its tax.**

The platform treats a journal update that leaves out the tax switch as "no tax", so editing a posted, taxed journal could silently remove its GST. Updates, bulk updates and draft finalizing now keep the journal's stored tax settings unless you change them. Finalizing a draft journal also keeps each line's tax profile and classifiers. Scheduled journal updates can set the tax switch and whether prices include tax; a taxed update that doesn't say is refused rather than guessed, because the platform cannot report the stored setting.

Cash entry updates that the platform cannot process today (changing notes, or editing the lines of a taxed entry) are refused with the fix: void the entry and create a new one.

Also new: search tax filing submissions with `search_filing_submissions` and `clio filing-submissions search`; get your organization's next document number with `clio references next`, and use `--auto-ref` when creating invoices, bills, credit notes and journals. A journal line in another currency can carry its own exchange rate, and scheduled journals can set their currency. Number filters that cannot be read, such as `FY2026` for a year, are refused instead of silently matching everything.

## [5.72.0] - 2026-09-24

**Sign-in that recovers on its own, and clearer answers when it cannot.**

When the platform rejects an expired sign-in, Jaz renews it once and carries on. A request that could create or move money is not sent again after a renewal; you get an "unconfirmed" result naming where to check. If someone signs in to Jaz again on the same computer, a running session continues only when the new sign-in is for the same person in the same organization. Otherwise it asks you to restart the connection, so it never quietly starts acting as someone else.

The Desktop extension now shows a sign-in command that works without the CLI installed (`npx -y jaz-clio@latest auth login`). `clio auth clear` also removes the browser sign-in, `clio auth add` warns when the browser sign-in still takes priority, and `clio health` and `whoami` show which sign-in is actually in use. A damaged sign-in file is named clearly, with the command to fix it, instead of silently falling back to a different organization's key. Sign-in errors now use the documented authentication exit code, and a sign-in rate limit says how long to wait.

Large MCP results that fit are returned whole in compact form, so the pseudo-SQL catalog arrives complete. Results that must be shortened now name the tool's own way to narrow them.

## [5.71.1] - 2026-09-24

**Attachments on scheduled journals work.**

Adding, listing and removing attachments on a scheduled journal used an address the platform does not have, so those calls failed. They now reach the right place. The fixed asset reconciliation summary no longer sends an account filter the platform cannot read, and the equity movement report lists the comparison periods it actually accepts.

The rest of this release tightens internal checks on how Jaz tracks the platform's API and on automated updates. No other user-facing changes since v5.71.0.

## [5.71.0] - 2026-09-24

**Updates are faster, and a paused subscription stays paused.**

Updating or finalizing an invoice, bill or credit note is now a single request. Jaz keeps the document's stored currency and exchange rate itself, so updates no longer depend on a separate read first.

Updating a subscription no longer switches a paused (inactive) subscription back on. The platform re-activates a subscription when an update leaves out its status, so Jaz now sends the stored status unless you set one. A cancelled subscription is refused with a note to create a new one. Subscription updates need the invoice template, because the platform rejects updates without it; `update_subscription` now asks for it up front.

## [5.70.0] - 2026-09-24

**Payment terms that stick, and classifier and inventory fixes.**

`clio contacts create` and `update` accept payment terms by name in any case (`net 30`, `NET_45`) or as 0, 7, 15, 30, 45 or 60 days. A term for a side the contact is not on is refused instead of silently dropped, and a one-flag `clio contacts update` no longer fails for missing fields. Bulk contact imports can set payment terms, including custom day counts. A bulk update that leaves terms out now keeps the stored ones instead of the platform turning them into "Custom". Contact status changes are refused because the platform cannot apply them.

Updating a nano classifier no longer needs its classes restated, and record-list classifiers keep their format. The CLI can add and delete classes and turn printing off. Account classifications list in full, and a new inventory balances tool and `clio inventory balances` show stock by status. Fixed-asset commands accept every purchase and sale transaction type.

## [5.69.0] - 2026-09-24

**Quick fix the lines on quotes, orders and purchase requests.**

Quick fix now edits line items on quotes, sales orders, purchase orders and purchase requests: price, quantity, account, tax, discount, classifiers and, on the purchase side, withholding tax. Order-level fields still go through the order's own update. The quick fix guide lists the exact shapes for discount and withholding tax on line edits, which differ from the ones used when creating a document.

Classifier selections can name a record such as a customer or supplier. Ledger Find & Fix explains when a record's tags would exceed the 1,000-character limit, and says more precisely what to do when its preview service is briefly unavailable.

## [5.68.0] - 2026-09-24

**Jaz Magic reads quotes, sales orders, purchase requests and purchase orders.**

Upload a quote, sales order, purchase request or purchase order and Jaz Magic drafts it for you. Quotes and purchase requests arrive as drafts, and orders arrive pending; your assistant tells you how to issue or activate each one. Document collection recognises folders named for these documents, while folders such as "Purchase Order Invoices" still become bills.

You can add internal notes when uploading a document. Files are checked against the 10 MB upload limit before sending, and document collection skips an oversize file, or a merged PDF of a type Magic cannot split, with the reason stated instead of failing partway. The claim upload limit now matches at 10 MB.

## [5.67.0] - 2026-09-24

**Record and apply payments you have not matched to an invoice or bill yet.**

Your assistant and `clio unapplied-payments` can now record money received or paid before you know which documents it settles, then apply it to invoices, bills or existing payments, reconcile it against a bank line, or remove it. New records start as drafts until you finalize them. Deleting a reconciled record releases its bank match. Once a record is fully applied it becomes a regular batch payment, and the assistant knows to look for it there.

Writes on these records are sent once. If an answer is lost, you get an "unconfirmed" result that says where to check before trying again.

## [5.66.0] - 2026-09-24

**Payments and documents are never sent twice, and a brief outage no longer signs you out.**

When the answer to a create, payment, credit application, approval or other money-moving request is lost in transit, Jaz no longer sends it again. Some documents, such as bills and manual journals, accept a repeated reference number, so a resend could book a duplicate. You now get an "unconfirmed" result that tells you which record to check before trying again.

The hosted connector at mcp.jaz.ai answers a temporary backend problem with "try again shortly" instead of "your sign-in is invalid", so Claude and ChatGPT keep your connection instead of asking you to reconnect. One organization's errors can no longer pause requests for other organizations.

When Jaz asks you to slow down, the wait it gives is now honoured and shown instead of retried blindly. Approving an invoice, bill or credit note is marked as irreversible, and your assistant confirms before approving. A quick fix where every record failed now reads as a failure. Ledger Find & Fix waits longer for large changes to finish from the command line.

## [5.65.1] - 2026-09-24

**Assistants find overdue invoices and follow the playbooks with the right tools.**

Asking for overdue invoices or bills now returns them. The assistant used to search for an "overdue" status that does not exist, which returned nothing without an error. It now looks for unpaid and partly paid documents due before today in your organization's timezone.

The month-end, quarter-end, year-end, audit, payment run, GST, credit control, bank reconciliation and supplier reconciliation playbooks, and the transaction recipes, now name tools and parameters that exist. Earlier text named some tools that were never available and used report parameters the tools ignore, so a general ledger meant for one account could come back unfiltered. The payment run and GST checks now include partly paid documents.

The MCP connection now states correctly that documents are created as drafts unless you ask to post them.

## [5.65.0] - 2026-09-23

Internal hosted-agent model update. No user-facing changes since v5.64.0.

## [5.64.0] - 2026-09-23

**Updating an employee no longer erases details you did not mean to change.**

Jaz now treats an explicit empty value on an employee update as "clear this field". Your assistant could send empty values for fields it was not changing, which silently removed an employee's phone, manager, employment type or linked login. Empty values are now ignored, and a field is cleared only when you ask for it by name (`clearFields`, or `--clear-email`, `--clear-phone`, `--clear-manager`, `--clear-employment-type` and `--unlink-user` on the CLI).

An employee's linked login can now be changed or removed on update (`--user`, `--unlink-user`). Creating an employee needs a name and a claim profile; a linked login is optional, so you can add offline employees.

## [5.63.1] - 2026-09-23

**Transaction recipes post correctly without a reference prefix.**

Running a recipe without a reference prefix now numbers each journal, bill and invoice from your organization's own series, and cash entries get a generated reference. Every posted step is linked to the recipe's capsule. Bills and invoices created by a recipe now carry only their own side, so a prepaid expense or deferred revenue document totals the recipe amount instead of twice it.

Every step is checked before anything is written, so a recipe that cannot run leaves nothing behind. If a step fails partway, the result says which steps are already in the books and which to check before posting again. The expected credit loss recipe now posts, dated from its start date, and does nothing when no adjustment is needed. The FX revaluation recipe is plan-only, because posting it would double-count revaluation that Jaz already performs.

## [5.63.0] - 2026-09-23

**Edit quote and order lines in place, and create them in any enabled currency.**

Updating a quote, sale order, purchase request or purchase order now edits its lines in place. Send each stored line with its id to change it, or mark it deleted to remove it. Earlier versions told your assistant to resend the full list, which added a second copy of every line. An update that would still duplicate lines is now refused before anything is sent, unless you explicitly ask to add lines.

Quotes, orders and requests can be created in a foreign currency, with an optional exchange rate. A draft quote or purchase request can be issued in place, and an order that Jaz Magic created as pending can be made active, instead of creating a second document.

## [5.62.0] - 2026-09-23

**Page and filter the general ledger, and fetch every record exactly once.**

The general ledger report now pages: ask for a number of rows (50 by default for AI assistants) and continue from the offset the result gives you. Filter it to one or more accounts, and group it by capsule. `clio reports generate general-ledger` gains `--limit`, `--offset`, `--all`, `--max-rows` and `--account`; with no paging flags it still returns the whole report.

Fetching everything now returns each record once for purchase items, currency rates and employee payouts. These lists count their offset in rows, and earlier versions stepped through them as pages, which repeated some records and skipped others.

A payment run now reviews every outstanding bill instead of stopping at the first 1,000.

## [5.61.3] - 2026-09-23

Internal test automation update. No user-facing changes since v5.61.2.

## [5.61.2] - 2026-09-20

**A clearer guided setup for your AI tools.**

Choose each tool where you want to use Jaz, then let your agent handle installation and guide sign-in. Claude Web and Desktop now follow the same connector setup, and ChatGPT offers separate links for its desktop and web apps.

Setup includes all supported Jaz skills, verifies access to your chosen organization, and explains how to use the installed skills. Start with examples for unpaid invoices, recording a payment, or comparing profit and loss by account. API-key instructions are available in a separate optional section.

## [5.61.1] - 2026-09-18

**Copy one complete prompt for a guided Jaz setup.**

The README links to `agent-setup-prompt.md`, which includes the initial request to paste into your agent. Choose your tools; the agent selects connection defaults, includes skills unless you opt out, and guides sign-in. Existing organization choices are reused, and setup verifies the selected organization through each connection before marking it ready.

The prompt also checks which skill names your agent actually exposes and keeps the handoff focused on using Jaz. Platform-required approvals and organization choices still apply when needed.

## [5.61.0] - 2026-09-18

**Sign in once to use Jaz from the command line and your local AI assistant.**

`clio auth login` opens browser sign-in. The CLI and local MCP connection share the session and renew access automatically. Choose an organization when your account has several; a single organization is selected automatically. API keys and saved key profiles still work.

Use `--org oauth:<organization-id>` for an OAuth organization or `--org <profile>` for a saved API-key profile. An explicit choice takes precedence over an inherited API key, and identity checks honor that choice. `clio auth logout` signs out locally; revoke access in Jaz to remove the authorization grant.

The setup guide walks your assistant through installation targets, sign-in, optional skills, organization selection, and getting started with Jaz. API-key setup remains available as an alternative.

## [5.60.2] - 2026-09-17

**The command line tells you when a new version is out.**

The "Update available" notice in the terminal stopped working in March. Now, when a newer version exists, `clio` shows a short notice after a command finishes, or offers to install it in one keypress when you start `clio` on its own. Each new version is mentioned at most once a day.

`clio update` now recognises the version you have. It used to report "vunknown" and reinstall even when you were already up to date.

The check only runs when you use `clio` yourself in a terminal. Jaz Accounting running as an MCP server (in Claude Desktop, Claude Code, Cursor or another assistant), commands run with `--json`, and output piped to another program are never checked. To turn the notice off, set `NO_UPDATE_NOTIFIER=1`.

The extension's Support link now opens the Jaz help center. It pointed to a GitHub page that is switched off.

## [5.60.1] - 2026-09-17

**The extension starts again in Claude Desktop 2.110.0.**

After Claude Desktop updated to version 2.110.0, Jaz Accounting closed a moment after launch with "Server disconnected". Turning it off and on, reinstalling it and updating it did not help. The cause was a background check for newer versions of Jaz Accounting that ran every time the extension started. Claude Desktop 2.110.0 does not allow an extension to start that kind of background process, and closes the extension when it tries.

The extension no longer runs that check, so it starts and connects as before. Your settings, API key and organizations are unchanged.

## [5.60.0] - 2026-09-16

**Find records across your ledger and fix them in one step, after a preview.**

Changing the contact, date, capsule or tags on a set of documents, or the account or tracking categories on their lines, used to mean one record type at a time: invoices in one call, bills in another, journals in a third, each with a list of ids collected first. Ledger Find & Fix finds invoices, bills, customer and supplier credit notes, journals and cash entries with one filter (a reference, a date range, a contact, an account) and plans one change for all of them.

Nothing changes until you have seen the preview. It lists every record it found, the ones it will change, and the ones it will leave alone with the reason, such as a void record. When one field cannot change on a record, for example a new contact that is not a supplier on a bill, that field is left as it is and the record's other fields still change. Applying runs exactly what the preview showed, once, within 30 minutes.

For assistants: `preview_ledger_find_fix` and `apply_ledger_find_fix`. Ask the way you would say it, such as "find & fix", "find and recode", "retag these", "re-date" or "move these to account X", and the assistant previews first. It shows you what would change and waits for your reply before applying: an apply in the same turn as its preview is refused. A plain "yes" to a preview now reaches the assistant on Telegram and by email instead of being taken as a thank-you, and by email only the inbox owner's reply applies a preview. If an apply's answer is lost, the apply keeps running for up to 4 minutes: the assistant waits that long before previewing those records again or re-reading them, and never applies that preview again.

Several applies can run at the same time. When two applies change records on one document at once, the one saved last can undo the other's changes, including fields and line items it did not set. Preview again to check the result.

In the hosted connector, the quick fix area is now marked as one that can overwrite records, so a host that asks before destructive actions asks before an apply.

From the command line: `clio ledger-find-fix preview` shows each record's values before and after, and `clio ledger-find-fix apply -- <previewId>` applies it. Keep the `--`: a preview id can start with a dash. Apply exits 1 unless every record changed.

When any change made through the assistant runs past its 30 second limit, the reply now says the change may still land and to check the records before trying again, instead of suggesting different parameters.

The GST filing and quarter-end playbooks named two tools that do not exist for correcting tax profiles. They now name the real one.

## [5.59.2] - 2026-09-13

**Setting a bank rule's condition now works from the command line too.**

The last release gave the assistant the ability to set, read and preserve the condition that decides which bank lines a rule matches. The command line did not get it. A rule created with `clio bank-rules create` was still built without a condition, which means automatic reconciliation never offered it — the rule sat in the list, applied if you ran it by hand, and otherwise did nothing.

`create` and `update` now take `--search-filter`, and `update` also takes `--clear-search-filter` to remove one. Leaving both off an update keeps the condition already on the rule, so changing a rule's name or account does not wipe the matching it was built on. Creating a rule without a condition now says so, rather than leaving you to wonder why it never fires.

`clio bank-rules get` prints the rule's condition, or tells you it has none. It previously showed only the name, action and id — everything except the field that decides whether the rule does anything on its own.

## [5.59.1] - 2026-09-12

**Bank rules can now carry the condition that decides which lines they match.**

A bank rule has two halves: what it matches, and what it posts. Only the second half could be set from here, so any rule created through the assistant or the command line was built without a condition — and a rule without one is never offered by automatic reconciliation. It would sit in your rule list, apply if you ran it by hand, and otherwise do nothing.

Creating a rule now takes its condition, reading a rule shows it, and updating a rule leaves it alone unless you say otherwise — so editing a rule's account or reference no longer wipes the matching it was built on. Conditions can test the description, reference, contact name, amount or date on a bank line.

## [5.59.0] - 2026-09-10

**Snap a receipt in Telegram, file it as an expense claim.**

Photograph a receipt in Telegram and ask for an expense claim, and nothing happened. Telegram's file links can only be opened with a token, so the platform could not fetch one — and on that channel the link is the only handle there is on the photo, so there was no other way to hand it over either. Bills and invoices had always worked, because that path downloads the file itself; claims was built from it without that step.

Claims now downloads it the same way, and so does the command line for both. The file is sent instead of the link, so the token in the link is no longer passed on to the accounting platform — on either path; bills and invoices were sending it too. (The link still travels to the assistant itself, as it always has, because that is how the message arrives.)

The file type is read from the file itself, since Telegram rarely reports it correctly, and the name is corrected to match, so extraction gets what it needs. That now includes HEIC, which is what an iPhone sends when you pick "send as file". Ordinary links are still handed to the platform exactly as before.

## [5.58.8] - 2026-09-10

**A file you attach is never quietly ignored in favour of a link.**

If you attached a document to a request and the assistant also named a source — a link, or an attachment id — the tools that create bills, invoices, credit notes, expense claims and attachments used the named one and threw your file away. Nothing was sent, nothing was said, and the document you actually provided did not reach your books. Folder sorting and bank-statement import already refused that combination; the other three did not, including the email path, where an inbound email body silently outranked everything else.

All of them now stop and ask which one you meant, naming the sources you actually passed rather than listing every one the tool accepts, and saying how to answer: send it again with no source named to use the file you attached, or without the attachment to use the link. A file attached on its own still works exactly as before, and so does a link on its own.

Two smaller corrections in the same area. Attaching a file to a transaction now refuses a link and an attachment id together, instead of quietly preferring the link while still sending the id — if you script that combination, it will now come back as an error. And the advice offered when no source is given is written for the surface you are on: it no longer suggests attaching a file where there is no way to attach one, or uploading in the dashboard for document types that cannot be linked that way.

## [5.58.7] - 2026-09-10

**Recording cash in, cash out and cash transfers works again.**

`clio cash-in create`, `cash-out create` and `cash-transfer create` had started failing outright with "Cash entries are always recorded as active and cannot be saved as a draft". The CLI asked for a draft on every one of them, the way it does for invoices and bills. The platform used to ignore that and post the entry anyway; it now refuses the request instead. Cash movements have no draft state, so asking for one was never meaningful.

The three commands no longer ask, and `--finalize` is gone from all of them: there is nothing to finalize. `cash-in update` and `cash-out update` were failing the same way and now work. The confirmation line after a create already reported the state the record is in, so it still reads "(active)".

Recipes that post a cash step were failing for the same reason and now run.

For assistants: `create_cash_in`, `create_cash_out`, `create_cash_transfer`, `update_cash_in` and `update_cash_out` no longer offer `saveAsDraft`. The two update tools also claimed an existing cash entry could not be edited and had to be deleted and recreated. That was wrong, and no delete tool exists to do it with; they edit in place.

## [5.58.6] - 2026-09-10

**When a document can't be accepted, the reply says what to do instead — and offers to open the right screen.**

The four tools that take a document — bills and invoices, expense claims, bank statements, and folder sorting — all ask for exactly one source. They answered a wrong or missing source four different ways, and two of them gave the refusal with no next step, so an assistant would often try the same thing again in a slightly different shape. All four now answer the same way: what was wrong, what to do about it, and that repeating the call cannot help.

The advice is now written for the tool you called. It no longer suggests uploading a file and passing an attachment id to a tool that has no place to put one, and a call that named two sources is told to drop one rather than handed a list of places to find a document it already has.

Each refusal also carries a link to the import screen for what you were doing — the bills or invoices importer, the claims importer, or the bank feed importer — so an assistant can offer that instead of guessing.

Note for anyone scripting the CLI: a link the platform will not fetch now exits 1 (invalid input) rather than 2 (unknown error), for `magic create --url`, `bank import --url`, `claims from-attachment --source-url` and `employees preprocess`.

## [5.58.5] - 2026-09-09

**The same link check now covers every tool that hands a link to the platform.**

Creating a claim from a receipt link, importing a bank statement from a link, and previewing an employee import sheet all pass that link to the platform to fetch. None of the three checked it first, so a link naming an address the platform should never reach was passed on without comment. The employee sheet preview was the sharpest of them, because it returns the fetched content straight back as a parsed table.

All of them now refuse such a link, and so does the same operation run from the command line. The rule is unchanged from the last release: an address we can recognise on sight is refused, and a link is never refused just because our own name lookup failed.

## [5.58.4] - 2026-09-09

**A working document link is no longer refused because our own name lookup had a bad moment.**

Most document links are not fetched by this extension at all — they are handed to the platform, which fetches them from its own network. A recent security fix started checking those links here first, and refused them whenever the local name lookup failed for any reason: a slow resolver, a rate limit, a machine with no working DNS. The link was fine; the message said it was not.

Those links now go through. Links that point somewhere the platform will not fetch are still refused, and the refusal no longer depends on DNS working: loopback, private, link-local and cloud-metadata addresses are recognised from the address itself. That now includes their IPv6 spellings, which were previously being resolved instead of recognised — and an ordinary public IPv6 address in a link is no longer refused by mistake.

## [5.58.3] - 2026-09-09

**A document fetched from a link is filed under a clean name.**

When a document was pulled from a URL, the filename recorded against the record came straight off the link's path, unchecked. A crafted link could put a path-like or unprintable name on a financial record. The name is now cleaned the same way everywhere, and falls back to a plain one when the link does not offer a usable name.

## [5.58.2] - 2026-09-09

**A refused link no longer reports the private address it resolved to.**

When a document link pointed somewhere the platform will not fetch, the refusal named the internal address it had resolved to. It now says only that the address is not publicly reachable, and the detail goes to the server log where an operator can see it. The link itself is still named, so the message stays useful.

## [5.58.1] - 2026-09-09

**A shared folder that turns out to be enormous is now refused with a clear message, instead of being pulled into memory.**

Downloading a Dropbox, Google Drive or OneDrive share had no size ceiling: a link that kept sending would keep being read. Cloud downloads are now capped at 200MB, matching direct links, and going over says so and suggests sharing a smaller folder rather than failing obscurely.

## [5.58.0] - 2026-09-09

**When a folder of documents produces nothing, it now says why — and the reason is the right one.**

Sharing a folder that yielded nothing used to report "19 files, 0 usable" and stop there. You could not tell whether the files were the problem, the folder names were, or something had gone wrong.

It now tells you which, because those need different answers:

- Files the platform cannot read here are named by kind ("19 .rar"), with what is accepted.
- Files it *can* read, but not for the type their folder implies — a CSV bank statement sitting in an invoices folder — are called out as misfiled rather than unsupported.
- Files another route handles, like HEIC photos, point at that route instead of being called unsupported.
- Documents that are perfectly readable and only sitting in a folder nobody could classify now name the folder and suggest renaming it or forcing a type. Previously these were told to convert their PDFs, which was worse than saying nothing.
- An empty folder simply says so.

## [5.57.0] - 2026-09-09

**Importing a pile of documents now ends with a link to where they went, instead of a count.**

Sorting and extracting a folder used to finish with "19 uploaded" and leave you to go and find them. It now hands back the screen each kind of document landed on — invoice drafts, bill drafts, credit note drafts — along with how many of each were submitted and how many failed, so a partial result reads as a partial result rather than a success. Bank statements point at bank reconciliation, and name the account they were imported against.

The assistant is told to pass those links straight through, so it no longer has to go and look them up separately, and to say the drafts are still being prepared — they appear as extraction finishes rather than instantly.

## [5.56.0] - 2026-09-09

**Attach a zip of paperwork to the conversation and it can now be sorted and drafted in place — and a document that cannot be reached is explained instead of retried.**

Attach a zip of mixed invoices, bills and credit notes and the assistant can sort it and create the drafts, without you first putting the file somewhere public. Bank statements attached the same way now import too. Attaching a single document instead of a zip is recognised and routed to the right place rather than failing.

Document types are no longer case-sensitive. Asking for `invoice` where the tool wanted `INVOICE`, or `credit-note-customer` where it wanted `CUSTOMER_CREDIT_NOTE`, used to be refused; both are understood now, and the same applies to every other list of allowed values in the product. When a spelling is corrected for you, the reply says so, so the next request can use the right one.

When a document genuinely cannot be reached — a file that exists only on the machine the assistant is running on, for instance — the refusal now explains that the Jaz server fetches documents itself, and names the routes that do work: upload in the dashboard and use the attachment, share a Dropbox / Google Drive / OneDrive link, or attach the file to the conversation. Previously it said the file could only be used from the command line, which was no help to anyone not at a command line, and led to the same failure being retried several times over.

A document URL is now checked before it is fetched, including after a redirect, so a link that points back into private infrastructure is refused rather than downloaded and stored as an attachment. Compressed archives are also bounded, so an archive that expands to far more than it appears to contain is refused rather than filling the disk.

## [5.55.15] - 2026-09-09

**A "make this the default" setting on claim types and profiles has been removed, because it never did anything.**

Claim types and claim profiles offered a default flag. The accounting platform stopped accepting it, and a request that set it came back successful with the setting silently discarded — so anyone who used it was told the change had been saved when nothing had changed. It has been removed rather than left in place looking functional.

The `--default` flag is gone from `clio claim-types create/update` and `clio claim-profiles create/update`. A script still passing it will now stop with "unknown option" instead of appearing to work — which is the point, but it is a change a scripted caller will notice. Searching claim types or profiles by default flag has also been removed, for the same reason: the platform does not hold the value, so the filter was quietly returning unfiltered results.

Posting rules are unaffected and keep their default setting, which does work.

## [5.55.14] - 2026-09-07

**Contradictory access grants are now refused instead of quietly granting more access.**

Asking to add someone as an admin *and* restrict them to particular modules is a contradiction. Both
the command line and the assistant used to resolve it the same way — by ignoring the restriction and
granting full admin, reporting success. Someone meant to have limited access got all of it, and
nothing said so.

Those combinations are now rejected, with a message naming the safe alternative. Granting an admin,
or granting per-module access, both work exactly as before.

## [5.55.13] - 2026-09-07

Internal release automation fix. No user-facing changes since v5.55.12.

An automated API-drift report stated that its informational findings were not the reason its tracking
ticket stayed open. They were. The report now says what the automation actually does.

## [5.55.12] - 2026-09-07

**Bank reconciliation guidance corrected: a retry is safe, and a partial match is not possible.**

The assistant was told that reconciling the same bank line twice would create duplicate journal
entries. It does not — the platform rejects the second attempt. That warning made the assistant
reluctant to retry a reconciliation it should simply have retried, and left it unprepared for the
error the platform actually returns.

It also now knows that a bank line must be reconciled for its full amount. Splitting one line across
several things — a 1,500 payment covering a 1,400 invoice and a 100 bank fee — needs the multi-line
cash journal, which was never explained.

## [5.55.11] - 2026-09-07

Internal release automation fix. No user-facing changes since v5.55.10.

The nightly job that checks dashboard links resolved its own alert but never closed it, so a
long-fixed alert stayed open reading as urgent. It now closes the alert when the problem clears.

## [5.55.10] - 2026-09-07

Internal performance change. No user-facing behaviour change since v5.55.9.

The assistant's standing operating policies are identical on every turn, but were being re-sent in
full each time instead of being reused. They are now sent once and reused, cutting about 13,000
tokens of repeated content from every turn on the chat and email assistants.

## [5.55.9] - 2026-09-07

**Statement of account exports no longer lose their download link.**

Exporting a statement of account succeeded but showed only "Export ready" — no file name, no link.
The file had been generated and was reachable; the response simply arrived in a different shape from
every other report, and the link was dropped on the way out. It now appears, as it does for every
other export.

The assistant also now knows what a statement of account needs: a contact. Dates are optional, and
leaving them out exports the full history. That was the one export whose requirement went
undocumented, so a request following the written guidance was rejected every time.

## [5.55.8] - 2026-09-07

**Asking for a report as a PDF no longer silently hands back a spreadsheet.**

Most report exports accept a PDF request and return an `.xlsx` file anyway, with no error. You asked
for a PDF, got a spreadsheet, and nothing said so. The assistant now tells you when that happens,
and still gives you the file.

The list of reports that genuinely produce a PDF was also wrong: it named four. Eleven do. Seven
reports you could have had as a PDF were being described as unavailable — including AR and AP
ageing, the tax ledger, equity movement, bank closing balance and the fixed-asset register.

## [5.55.7] - 2026-09-07

Internal release automation update. No user-facing changes since v5.55.6.

Adds a check that the activity-summary classification tables can only name tools and groups that
actually exist, so a rename cannot quietly turn a described action into an unlabelled one.

## [5.55.6] - 2026-09-07

Internal release automation fix. No user-facing changes since v5.55.5.

The nightly job that refreshes the dashboard link list could publish a removal before its own safety
check reported, which could take a release offline. It now refuses to publish that change at all.

## [5.55.5] - 2026-09-07

**Fixed-asset write-offs pointed at a status that does not exist.**

Ten instructions across four playbooks used `WRITTEN_OFF` as a fixed-asset status. There is no such
status, and searching for it is not an error — it simply matches nothing, so a year-end review
asking "which assets were written off?" answered "none" every time.

Writing one off is its own operation rather than a status change: the assistant now uses the discard
action, and reviews look for `DISCARDED`.

The check that catches this class now covers the values a playbook asks for, not just the field
names — so a status, type or method that the tool would never accept is caught before release.

## [5.55.4] - 2026-09-07

**Job playbooks asked for a sort order the API silently ignored.**

Fifteen instructions across seven playbooks sorted results with `sort: 'valueDate:asc'`. That is not
a parameter any search accepts, and it is not rejected either — it is ignored. So a step that asked
for oldest-first quietly got newest-first, and a reconciliation or payment run walked its records in
the opposite order to the one written down.

Two of those also named a field that cannot be sorted on at all.

Every correction was checked against a live account, and the check that catches this class now
covers a search call's other arguments, not just its filter.

## [5.55.3] - 2026-09-07

**Supplier reconciliation and payment-run playbooks asked the API for fields that do not exist.**

Seven of the bundled job playbooks told the assistant to search payments, bills, credit notes,
journals and capsules using filter names the API does not accept. An unrecognised filter name is
rejected outright, so each of those searches returned an error instead of results.

The most serious was in the payment run. Its duplicate-payment check — the step that stops a re-run
from paying every supplier a second time — searched for payment references using both a wrong field
name and a wrong operator, so it could never find the payments it was looking for.

Two of the corrected instructions asked for something the API does not offer at all: capsules cannot
be searched by type, and journals cannot be searched by capsule or by fixed asset. Those playbooks
now say so, and say what to do instead.

Every correction was verified against a live account.

## [5.55.2] - 2026-09-07

**Reconciliation review no longer hides missing bank-line detail.**

When you ask for reconciliation suggestions with review detail, each line is shown next to the bank
record it matches — the date, amount, counterparty and description you check the match against. If
that bank-record lookup failed, every line came back with no bank detail at all, which looks exactly
like a line that has no bank record. There was no way to tell the difference, so a match could be
approved on evidence that was never actually read.

The lookup can still fail, but the response now says so.

## [5.55.1] - 2026-09-07

**Transaction summaries now include payments, and no longer fail on a voided record.**

Asking the assistant to summarize an invoice or bill fetches the record, its attachments and its
payment history together. Three parts of that were broken:

- **The payment history was never there.** It was fetched the wrong way, the request was rejected
  every time, and the error was hidden — so a paid invoice was summarized as though no payment
  had ever been made against it.
- **Credit notes never showed their refunds.** A refunded credit note was summarized as though
  no money had moved.
- **A voided record returned nothing at all.** Attachments cannot be listed on a voided invoice or
  credit note, and that one failure discarded the whole summary, reporting it as "not found" when
  the record was there all along.

A summary now comes back even when part of it cannot be fetched, and names the part that was
missing instead of leaving it out silently. A count you can see is a count that was actually
read: if a section could not be fetched, it is absent and flagged, never shown as zero.

## [5.55.0] - 2026-09-07

**Get a link to any screen in Jaz, from the terminal.**

```
clio navigate --search "profit"          # find the destination
clio navigate reports.profit-and-loss    # get the link
```

Search understands accounting words, not just the dashboard's: `--search invoice` finds the sales
screens, `bill` finds purchases, `credit note` finds credits.

Add `--resource-id` to link straight to one record, and `--org-id` if you want the link to name
the organization explicitly rather than opening wherever the reader already is.

Only the URL is printed, so `clio navigate <destination> | pbcopy` copies a link and nothing else.

Works without an API key.

## [5.54.0] - 2026-09-07

**Two more things you can now do from the command line.**

`clio modules` shows which features are switched on for your organization, and which roles can
use each one. A module can be enabled and still refuse you, because access is per role, so the
roles column is usually the answer to "why can't I do this".

`clio report-templates` browses your saved report layouts.

```
clio modules list
clio report-templates list
clio report-templates search --report-type BALANCE_SHEET
```

Both are read-only: modules are provisioned for you, and templates are authored in the app.

Known limitation while we fix it upstream: of the three report-template search filters,
`--report-type` is reliable. `--report-category` currently fails unless you also pass
`--report-type`, and `--default` fails either way.

## [5.53.1] - 2026-09-07

"Transfer 1000" no longer picks your bank accounts for you.

The assistant was told that this phrase meant a cash transfer between "the two most
common bank accounts". Nothing it can read ranks accounts by how often they are
used, so that instruction had it choose a pair on no evidence — and a cash transfer
records as active, not draft. A wrong pair misstates the balance of two accounts and
has to be found and removed before either reconciles.

It now reads the amount from the phrase and nothing else. If the accounts and the
direction are both clear from what you said, it uses them and tells you which way the
money went. If they are not, it asks which account out and which account in — and if
you have fewer than two bank accounts it says a transfer is not possible and asks
whether you meant money in or money out.

Two transfers are now refused outright rather than recorded: one where the same
account is on both sides, and one where the two halves disagree on the amount. Neither
is a transfer, and neither can be quietly undone once recorded, so nothing is written
and you are asked to confirm the direction and the amount.

The assistant also picks a chart-of-accounts code more honestly. It could previously
present a guess as though it were the code you used last time; it now either looks the
previous one up or says it chose on what the transaction is for.

Also corrected what the assistant says about itself: two of the seven skills were
missing from the list it answers from, and the count of API rules appeared twice with
two different numbers.
## [5.53.0] - 2026-09-07

**Run reports as SQL from the command line.** `clio sql` (or `clio pseudo-sql`) queries the
curated reporting schema directly, so you can answer a question that no built-in report covers
without leaving the terminal.

```
clio sql preview "SELECT contact_id, total FROM invoices WHERE status = 'PAID' LIMIT 20"
clio sql export  "SELECT * FROM invoices WHERE issue_date >= '2026-01-01'" --download
clio sql schema invoices
```

- `preview` prints up to 100 rows as a table, and tells you when more rows match.
- `export` runs the full query and hands back a CSV. It waits for the job by default; add
  `--no-wait` for a job id you can check later with `export-status`.
- `schema` lists the available tables, or one table with its columns and the joins that touch it.
- `syntax` prints the query language reference.

Queries are read only. Long ones can come from a file with `--input query.sql` instead of being
quoted on the command line.

This was already available to assistants; it had no command a person could type.
## [5.52.4] - 2026-09-07

**Correcting the previous release note.** 5.52.3 said searching report templates returns a
conventional response. It does not: that search returns a bare list with no wrapper, and the
reference documentation repeated the wrong version in two more places.

Searching them works, and always did. But it works because the client repairs the shape, not
because the shape was fine, and the note credited the wrong thing. The corrected description is
now in the API reference the assistant reads, so answers about this endpoint match what it
actually returns.

## [5.52.3] - 2026-09-06

Listing report templates returned nothing on organizations that have them.

The list returns its rows under a different name than every other listing, so the
usual place to read them was empty and the count said zero. Measured against an
organization holding twelve templates: twelve rows present, `data` empty,
`totalElements: 0`. No error — it simply read as "you have none".

Searching them was never affected.

**Correcting the previous release note.** 5.52.1 said this endpoint returned a
plain list. It does not, and neither does its search. The list uses its own key
and the search was already conventional. That note repeated a description that had
never been checked against the live API; it has now been, and the reference docs
are corrected too.

## [5.52.2] - 2026-09-06

Document version history is listed **oldest first**, not newest first.

The description said the opposite. Anyone following it to "restore to the earliest
version" picked the most recent one instead — which restores a document to the
state it is already in, returns success, and changes nothing. A silent no-op that
looks like a working restore.

Measured on a real document: `versionAt` ascends down the list, `CREATED` is the
first entry, and the last entry is the current state.

Restoring itself was never broken.

## [5.52.1] - 2026-09-06

`--all` could return every row twice.

When a listing came back complete in the first response — everything the server
had, in one go — asking for all pages asked again anyway, and the same rows were
added a second time. The count shown stayed correct while the rows underneath it
doubled, so nothing looked wrong. Large listings could also fail outright. Now a
first response that already holds everything is recognised as complete.

Report template listings are also more consistent. They came back as a plain list
where every other listing returns a counted envelope, so anything reading the
count got nothing to read. Both shapes are understood now, and these listings
return the same shape as the rest.

Two corrections on report-template search, both from reading the API's contract
rather than assuming it matched its neighbours:

- Searching by report type sent the value wrapped in a match expression. That
  field takes a plain value, so the filter may not have applied.
- `query` is no longer offered. The endpoint never accepted one, so it could only
  ever have been ignored.

**If you read `list_organization_report_templates` output directly:** it now
returns `{data: [...], totalElements, totalPages}` like every other listing tool,
where it previously returned a bare array.

## [5.52.0] - 2026-09-06

You can now browse the purchase-side catalog from the command line.

```
clio purchase-items list
clio purchase-items get <id>
clio purchase-items search --name "Widget"
```

These are the items you can be billed for. Search matches on an exact name,
reference or currency code — this endpoint takes plain values, so there is no
partial-match option here.

Read-only because that is what it is upstream — there is no create, update or
delete for purchase items. Maintain them through `clio items`.

## [5.51.0] - 2026-09-06

**Changed exit codes:** a mistake in what you passed now exits `1`, not `2`.

Commands check some things before sending anything — that an id looks like an id,
that a batch is under its ceiling and has no duplicates, that a required note is
not blank. Those checks were reported the same way as a server failure: exit `2`,
and an error labelled as ours rather than yours.

That matters most for anything automated. The label is the signal for whether
trying again with different input can help — and saying "our fault" about an id
you can fix leaves a script or an agent no reason to change it, and every reason
to send the same thing again.

Now, for the commands that talk to the API:

- `1` — the input needs changing (bad id, duplicate or over-limit batch, blank
  required text, unknown document family)
- `2` — the request was fine and the API refused or failed, or something broke on
  our side
- `3` — authentication

Offline commands (`calc`, `jobs`, `init`, `schema`) still exit `1` for any failure,
which is unchanged. On every command, `--json` puts the reason in `error.code`, and
that is the more reliable thing to branch on than the number.

Nothing about which inputs are accepted has changed; only how a rejection is
reported. If you have a script branching on exit `2` for a bad id, it needs to
branch on `1`.

Also fixed: a rejected input no longer suggests an unrelated recovery step. The
suggestion was picked by matching the error text, and the error text quotes what
you passed — so an id of `401` was answered with "run clio auth whoami", and an id
of `rate limit` with "wait 30 seconds, then retry". Both sent you back to try the
same thing again.

## [5.50.0] - 2026-09-06

`clio approvals` — approve documents, or send them back for changes, without
dropping to `clio mcp-call`.

You could already find documents awaiting approval. Acting on them was the part
with no command.

```
clio approvals approve <id> -e invoices
clio approvals request-changes <id> -e sale-orders -m "Wrong cost centre"
clio approvals bulk-approve -e bills --ids id1,id2,id3
clio approvals bulk-request-changes -e claims --ids id1,id2 -m "Missing receipts"
```

Approving posts the document's ledger entries and makes it live. It is one-shot
and there is nothing to undo, so the command is careful about one thing: a refused
approval does not always arrive as an error. It reads the per-record result rather
than the response status, names the reason, and exits non-zero — so a script
cannot record an approval that never happened.

It is equally careful about not knowing. If the response carries no per-record
outcome at all, the command says UNCONFIRMED and exits non-zero rather than
assuming the best. Nothing was proven either way, and a ledger posting is not
something to guess about.

`request-changes` accepts more document types than `approve` does — orders,
quotes, purchase requests and claims as well — and its message is required,
because it opens the thread and is the only record of why.

Bulk runs asynchronously and returns a job to poll; it never reports per-document
outcomes inline, and the command says so rather than implying the work is done.

## [5.49.0] - 2026-09-06

**Breaking:** a search term typed as a bare word is now an error instead of being
ignored.

Most search commands take their criteria from flags — `--name`, `--reference`,
`--status` and so on. A bare term was accepted and then dropped, so the command
ran an **unfiltered** search and returned the first page of everything. No error,
no warning: the results looked like search results, they were just answering a
different question.

Twenty-nine commands behaved this way, including `contacts`, `invoices`, `bills`,
`journals`, `payments`, `items`, `claims payouts`, `employees balances` and
`subscriptions search-scheduled`. They now stop with "too many arguments", and
`clio <group> search --help` lists the flags to use instead.

The commands that **do** take a term — `accounts`, `tags`, `capsules`,
`org-users`, `bank-rules`, `contact-groups`, `nano-classifiers` — still take it.
What changes for them is the second word: `clio accounts search Trade Receivables`
used to send exactly the same request as `clio accounts search Trade`, quietly
dropping "Receivables". It now says so. Quote the term to search for both words:
`clio accounts search "Trade Receivables"`.

If you have scripts passing a bare term, they were not filtering — they were
returning an arbitrary page. Move the term onto the matching flag:
`clio contacts search --name "ACME"`.

Also fixed: resolving a contact by name inside a transaction recipe searched an
unsupported field, so it silently matched against an arbitrary 50 contacts rather
than the ones you named. Contacts outside that group could not be found.

## [5.48.3] - 2026-09-06

A clearer message when the SQL query feature is switched off for your
organization.

Asking for a SQL query while the feature is disabled returned a validation error
telling you to check your field values against the tool description. The field
values were not the problem, and the description was accurate — so the advice sent
you back to rewrite a query that was already correct, and the rewrite failed the
same way.

The message now says the query text is not what was rejected, that rewriting it
will not help, and that enabling the feature is an organization setting rather than
something the caller can change. It also warns that the table catalog stays
readable while the feature is off, so seeing a table listed is not a sign that you
can query it yet.

## [5.48.2] - 2026-09-06

Internal release automation and test-suite fixes. No user-facing changes since the
previous release.

## [5.48.1] - 2026-09-06

You can now set the currency and exchange rate when updating a journal, a cash-in
or a cash-out. Creating one of these has always accepted a currency; updating one
did not, so there was no way to correct a rate or switch a document to a different
currency after the fact.

This matters more than it used to. The platform recently stopped rewriting the
exchange rate when you edit something unrelated — previously, changing only a
reference on a journal booked at your own agreed rate could quietly move it to the
market rate for that date. Now the booked rate stays put unless you say otherwise,
and saying otherwise is what this release makes possible: send the currency with a
rate to set it exactly, or without one to take the market rate for the value date.

## [5.48.0] - 2026-09-05

Documents now take the organization's own number instead of an invented one.

Rule 104 used to say: generate a reference with a timestamp when the user does
not supply one. It said that because the API offered nothing else. Those
documents sat outside the organization's numbering series, and they consumed a
number from it anyway, because the counter advances on insert whatever the
reference field says. An invented number silently burned a real one and left a
gap nobody caused.

- `get_next_reference` previews the organization's next number for a document
  family, the same number the web application prefills. Reading does not reserve
  it.
- `autoReference: true` on the eight create tools takes that number directly.
  Numbering stays opt-in: omitting a reference still does not auto-number.
- The reference is resolved before the retry boundary and sent as a literal, so
  a retried create carries the same number rather than minting a new one.
- Purchase-side guidance is unchanged in substance: use the supplier's own
  document number, and only fall back to the series when their document has
  none. The model still never invents a number.

Consolidating the wiring onto one `applyReference` helper fixed four wire
defects that typecheck and the full suite had both missed: `create_bill`
unwired while leaking the flag upstream, `create_journal` binding nothing, both
credit notes sending a reference and the flag together, and `create_invoice`
passing blanks. A body-shape test now asserts that no create body ever puts
`autoReference` on the wire.

## [5.47.43] - 2026-09-05

Two corrections after a platform update.

Sending a line item's account under its read-side name now works, and the
assistant no longer says otherwise. It used to warn that the value had been
dropped and tell you to send the request again — which, on a create, made a
second invoice or bill. The platform accepts that name now, so the note says so.
Where it still is not accepted, the warning remains, and it now tells you to
correct the record rather than create another.

Fixed assets can also be registered and sold against cash entries and transfers,
not just manual journals. The platform added those four options; this release
catches up, and the three places that had each allowed a different set now agree.

## [5.47.42] - 2026-09-04

`clio schema` reported a different number of tools than the rest of the CLI. It
counted 369 where `clio mcp` and the hosted server both report 368, because it
included an interactive control that only works inside a chat and is served
nowhere else. It now reports the same 368, and the per-group rows add up to that
total, which they did not before.

## [5.47.41] - 2026-09-04

Internal release automation update. No user-facing changes since 5.47.40.

Two deployment jobs that share one directory on the server could run at the same
time and collide, which skipped a release for one of the two channels. They now
take turns.

## [5.47.40] - 2026-09-04

Seven examples in the documentation named commands and options that do not exist,
so copying them produced an error. `clio reports pdf` was never a command — a PDF
comes from `clio exports download --format PDF`. The leave-accrual calculator's
flags were documented under old names. The account-resolution example used a
command that has no `--account`. A depreciation example passed a date the
calculator does not take, and a document-collection example passed a decryption
flag that never existed, since decryption is automatic. A bank-import example passed
the file as a bare argument when it needs `--file`.

## [5.47.39] - 2026-09-04

`clio schema` listed commands that do not exist. Its CLI Command column showed a
command for every group, but fourteen of them were never real — running one
printed the general help and reported success, so there was no sign anything was
wrong. Five of the fourteen do have a command under a different name and now show
it; the other nine have no command of their own and now say so, pointing at
`clio mcp-call`, which reaches every operation.

## [5.47.38] - 2026-09-04

Internal consolidation. No user-facing changes since 5.47.37 — the `list`
commands behave identically, verified against live output before and after.

## [5.47.37] - 2026-09-04

`clio bills create` now warns before recording the same bill twice. Creating a
bill from the same supplier, on the same date, for the same amount used to go
through silently — bill references are not unique, so nothing caught it, and a
duplicate bill becomes a duplicate payment. It now stops and shows you the bill
it found. Genuine repeats still work: pass `--allow-duplicate`.

## [5.47.36] - 2026-09-04

Failed commands now tell you how to fix them. The platform's specific recovery
advice — which account a claim type needs, why an employee will not bind, which
line item is missing its GL account — already existed and only reached AI
assistants. Running the same command yourself returned the bare error. That
guidance now appears in the CLI too, in plain text and in `--json`, along with a
command you can run next.

## [5.47.35] - 2026-09-04

`--all` now works properly on six more commands. Fetching everything is capped at
1,000 rows, and when the cap bites the CLI says so and tells you to raise it with
`--max-rows` — but `clio bank-rules list`, `fixed-assets list`, `subscriptions
list`, `contact-groups list`, `custom-fields list` and `inventory items` did not
accept that option. Anyone with more than 1,000 rows got 1,000 with no way to ask
for the rest. All six now take `--max-rows`.

## [5.47.34] - 2026-09-04

Deleting an invoice, bill, journal or credit note now tells you what actually
happened. Deleting one that is still active does not remove it — it voids it and
keeps it on the books — but the command reported "deleted" either way. It now
says "voided" when that is what occurred, and reports the same outcome in
`--json`.

These commands also gained `--force`, to remove a record outright instead of
voiding it, and `--internal-notes` to record a note with the void. Without
`--force` there was no way to remove an already-voided document from the command
line at all.

## [5.47.33] - 2026-09-04

Error messages from online commands are no longer cut off when piped to another
program. A large error — an upstream response included in the detail, for
instance — used to be truncated partway through, leaving a caller with a failure
result and an unreadable explanation. The full message now arrives.

## [5.47.32] - 2026-09-04

A mistyped option now gets a one-line error instead of a page of internals.
Commands that run offline — `clio schema` among them — used to answer an unknown
`--format` value with a raw crash dump: eleven lines of stack trace, the paths of
files on your own machine, and the sentence explaining the problem buried in the
middle. They now say what is wrong the same way the rest of the CLI does, and
`--json` returns the same structured error shape it already used elsewhere.

Errors reported to automation now say whether the problem was your input or
ours, so a tool retrying a request no longer loops against a fault a retry
cannot fix. Long error messages also survive being piped to another program
instead of being cut off partway through.

## [5.47.31] - 2026-09-04

Internal release automation update. No user-facing changes since 5.47.30.

Deployments now reclaim disk before building rather than only after, so a build
server that has filled up can recover on its own instead of failing every
release until someone clears it by hand.

## [5.47.30] - 2026-09-04

Reconciling a bank entry in the wrong direction now explains itself. Matching a
money-in entry as a bill payment, or money-out as an invoice receipt, returns an
error named "Invalid business transaction type" — which sends you looking for a
transaction type that is not the problem. The response now says the direction is
what was rejected, which endpoint expects which, and that retrying unchanged will
not help.

## [5.47.29] - 2026-09-04

Cash transfers had the same problem cash entries did: creating one said it made a
draft, when transfers are finalized on creation whatever you ask for. It now
reports the state the record is actually in.

The same change is applied to invoices, bills, journals and both credit notes,
where the draft setting does work and the message is unchanged. On those, a
finalized record now names its real status, so an invoice created with --finalize
reads "(unpaid)" rather than "(finalized)" -- the same word a later lookup shows.

## [5.47.28] - 2026-09-04

Creating a cash entry said it made a draft. It did not. Cash in and cash out are
finalized on creation whatever you ask for, so the confirmation line said
"(draft)" over a recorded cash movement. It now reports the state the record is
actually in.

Nothing about the records themselves has changed, and the --json output was
always correct. If you have created cash entries expecting a draft to review,
they were live.

## [5.47.27] - 2026-09-04

Sending line items to the flat bulk-upsert now says so. There are two variants
for invoices and bills: the flat one takes an amount per row, the other takes
line items. Sending line items to the flat variant was accepted without comment,
and because the amount lives inside those line items, the record was written at
zero.

The call now returns a note naming the variant that reads line items, and saying
the amount did not arrive. The record is still written, so check any rows created
this way.

## [5.47.26] - 2026-09-04

`clio auth whoami --org <label> --json` printed the stored API key for that
profile. It now returns only the organization name, currency, country and the
date the profile was added, which is what the same command without --json has
always shown.

If you have run that command, the key was written to your terminal and to
anything capturing it, such as shell history or CI logs. Consider rotating the
key for any profile you inspected that way.

Also corrected: the CLI guide said `--all` returns up to 10,000 rows. The limit
has been 1,000 since April; pass --max-rows for more.

## [5.47.25] - 2026-09-04

The CLI guide said every create makes a draft. That is true only for
transactions. Contacts, items, accounts, tags, tax profiles and the other
master-data records have no draft state at all and are live the moment the
command returns, which the guide now says.

An assistant reading the old wording could believe it had something to review
before a record took effect, and skip a confirmation on that basis.

## [5.47.24] - 2026-09-04

The remaining calculator and transaction-recipe options now reject values they do
not support, instead of accepting them and computing something else.

This is the same fault fixed for depreciation method in 5.47.23, found in eleven
more places. Two of them were on transaction recipes, which post journal entries
rather than preview them: asking for a straight-line schedule produced a capsule
titled "STRAIGHT-LINE Depreciation" whose workings were 150% declining balance.

Frequency behaved the same way and was less predictable: an unsupported value
produced monthly figures under one method and annual under another, and neither
matched the documented default. Compounding did stop, but reported the term as
the problem rather than the value.

Every supported value behaves exactly as before.

## [5.47.23] - 2026-09-04

The depreciation calculators no longer accept a method they do not support. Any
value other than sl, ddb or 150db used to be taken without complaint and then
computed as 150% declining balance, while the result reported back the method you
asked for. Writing "straight-line" instead of "sl" therefore returned a schedule
that was not straight-line: on an asset costing 3,600 over three years, first-year
depreciation came back as 1,800 where straight-line is 1,200.

Nothing about the three real methods has changed, and each still produces the
same schedule it always did. An unsupported value is now refused, and the message
lists what is accepted.

## [5.47.22] - 2026-09-04

The workflow examples in the CLI guide now run. Nine of them named a command or
a flag that does not exist, so an assistant following them step by step hit
"unknown option" or "unknown command" partway through. Five of the eight
documented workflows were affected, including the invoice lifecycle, which could
not get past finalizing the invoice it had just created, and document
collection, which named a command that was never registered.

Nothing changed about the commands themselves. The guide was describing a CLI
that did not exist in those nine places, and now describes the real one.

## [5.47.21] - 2026-09-04

Internal release automation update. No user-facing changes since 5.47.18.

## [5.47.20] - 2026-09-04

Internal release automation update. No user-facing changes since 5.47.18.

Release notes are now checked before a version can ship. Fourteen releases went
out carrying a placeholder instead of a description of what changed, which is
what the "what's new" pane showed. That can no longer happen quietly.

## [5.47.19] - 2026-09-04

Internal release automation update. No user-facing changes since 5.47.18.

## [5.47.18] - 2026-09-03

Editing a foreign-currency invoice, bill or credit note keeps it in its own
currency. Changing something small, a line item or a date, used to rewrite the
document into your organization's base currency at a rate of 1, so a bill for
EUR 8.31 became USD 8.31. The amount looked right and the value was wrong, with
no warning. Finalizing had the same fault, and a finalized document can only be
voided, so this one was worth catching. Currency is now carried through every
edit unless you deliberately change it.

Restoring the earliest version of a document no longer deletes it. The version
history lists a first entry called CREATED, and asking to restore that one
removed the record and reported success. It is now refused.

Updating a line on a bill keeps its account. Sending the account back the way it
was read used to be accepted and then discarded, leaving the line unposted with
no error to notice.

Large reports come back readable. A general ledger covering a long period could
return more than any assistant could take in, which meant a slow answer built on
a payload that had to be skimmed. Reports are now trimmed to a workable size and
say so, including how many rows were left out, so you can narrow the dates or
export the full set instead of being told a partial answer is the whole one.

Asking what data is available is now its own small request, so questions about
the data model are quicker and cost far less than they did when the entire
catalog came back with every query.

`--org` works in front of the command as well as after it, so
`clio --org acme bills search` is accepted rather than rejected as an unknown
option. `clio auth whoami` names the organization actually in use; it could
previously print one label while operating on another.

Subscriptions offer the repeat intervals that work. Quarterly was listed and is
rejected by the platform; daily and one time were missing and are not. Search
filters no longer suggest a field format the platform refuses.

## [5.47.17] - 2026-09-04

Large results come back in a size your assistant can use when Jaz runs as an MCP
server (Claude Code, Claude Desktop, and the hosted connector). Each tool's size
limit used to apply only inside the Jaz chat assistant, so a long general ledger
could arrive whole, hundreds of thousands of characters at once. It is now trimmed
to the tool's limit and says how many rows were left out.

## [5.47.16] - 2026-09-03

Internal test tooling update. No user-facing changes since v5.47.15.

## [5.47.15] - 2026-09-03

Internal test update. No user-facing changes since v5.47.14.

## [5.47.14] - 2026-09-03

Internal release automation update. No user-facing changes since v5.47.13.

## [5.47.13] - 2026-09-03

Editing a foreign-currency invoice, bill or credit note keeps its currency and
rate. An update that only changed lines or dates used to rewrite the document
into your organization's base currency at a rate of 1, and finalizing a draft had
the same fault.

`--org` is accepted before the command as well as after it. `clio auth whoami`
shows the profile label actually in use, and none when a raw key is in use. The
local MCP server picks up a key added with `clio auth add` without a restart.
With `--json`, API errors now include the endpoint and the response body, which
is where field-level detail appears.

## [5.47.12] - 2026-09-03

Editing a line on a bill, invoice or credit note keeps its account. Sending the
line back the way it was read used to succeed and drop the account. Restoring the
earliest (CREATED) version of a document is refused, because it deleted the
document while reporting success. An update that failed with a non-JSON error is
no longer re-sent.

The pseudo-SQL catalog and its syntax guide are now two requests
(`get_pseudo_sql_schema` and `get_pseudo_sql_syntax`), and the catalog can be
scoped to one table, so asking about the data model costs far less.

## [5.47.11] - 2026-09-03

Search guidance no longer suggests calls the platform rejects. A raw filter on a
related field uses the nested form (`{"contact": {"name": ...}}`), not a dotted
key, and the sort field now names each entity's default.

## [5.47.10] - 2026-09-03

On the hosted connector, five accounting areas now mention operations they
already contained, so requests for your organization context, ledger highlights,
a transaction summary, a trial balance transfer, or a claim from an attachment
find the right area.

## [5.47.9] - 2026-09-03

Two required fields are now explained to the assistant: `printable` on nano
classifiers, and each rate's value and direction when saving exchange rates in
bulk.

## [5.47.8] - 2026-09-03

Running a recipe now carries the same field guidance as planning one. The inputs
of the tool that posts recipe entries had lost their descriptions.

## [5.47.7] - 2026-09-03

Internal test update. No user-facing changes since v5.47.6.

## [5.47.6] - 2026-09-03

Subscriptions offer the repeat intervals the platform accepts: daily and one time
are available, and quarterly, which is always rejected, is gone. Changing a
subscription's transaction template now reaches the platform instead of being
discarded.

## [5.47.5] - 2026-09-03

The CLI reference in the jaz-cli skill matches the real CLI. It named 78 flags and
3 commands (`cashflow delete`, `magic search`, `attachments table`) that do not
exist, so following it produced "unknown option".

## [5.47.4] - 2026-09-03

`--format` is gone from the commands that never honoured it. Asking a single
record for `--format csv` used to print the ordinary human output and report
success; it now tells you the option does not apply. Use `--json` on those
commands, which has always worked. Nothing changed for list, search and report
commands, where `--format` does what it says.

`clio catalogs` gained `--json` on every subcommand, so its output can be read by
a script. `clio capsules move` did too.

`clio contacts get` shows the email address again instead of a placeholder.

## [5.47.3] - 2026-09-02

Custom fields now work the way the form suggests. Choosing which documents a
field appears on is applied instead of ignored, so a new field no longer shows up
on nothing. You can also create a field that offers a list of your customers,
suppliers, contacts, employees or users to pick from, which was not reachable
before. Renaming a field no longer switches off "show on PDF documents".

Adding or removing contacts from a contact group now takes effect. The change was
previously accepted and discarded.

Activating and deactivating an item is done from the bulk item update, which is
where it has always worked. The single-item update no longer offers a switch that
did nothing.

## [5.47.2] - 2026-09-02

Tax profiles with a rate of 0 can be created and updated from the command line
again — every exempt, zero-rated and out-of-scope profile carries rate 0.

## [5.47.1] - 2026-09-02

Scheduling a recurring journal no longer fails when you don't supply your own
reference. One is generated for you, as it already was for invoices, bills and
credit notes.

Creating a custom field no longer fails when you leave "show on PDF documents"
unset. It now defaults to off, which is what the field always said it did.

## [5.47.0] - 2026-09-02

Create inventory-tracked items from the command line. `clio inventory create` can
now set the COGS, purchase and sale accounts an inventory item needs, so it builds
a fully linked item instead of an unlinked one. It also tells you up front which
fields are missing rather than letting the server reject the request.

Clearer inventory item requirements. The tool now asks for the unit of measure and
all three account links, which the API has always required, and says which kind of
account each one has to be: a Direct Costs account for cost of goods sold, and an
Inventory account for purchases. Two settings that had to be on for every tracked
item are no longer asked for at all.

Read a single account by id with `clio accounts get`.

## [5.46.0] - 2026-09-01

Approve and send back documents awaiting approval. You could already find what was
pending; now you can act on it. Approve an invoice, bill or credit note singly or
up to 100 at once, or send one back for changes with a message that opens a
collaboration thread. Sale and purchase orders, quotes, requests and claims can be
sent back too. Approving posts the ledger and cannot be undone, so a record that is
not awaiting approval is refused rather than approved twice.

Document version history. List the versions kept for a journal, bill, invoice or
credit note, read any one of them, and restore the document to it. Restoring
replaces the current version.

Payment runs no longer overstate what you owe. A bill with payments already
recorded against it was being listed at its full amount rather than its remaining
balance, so a 4,665.20 bill with 4,000 paid appeared as 4,665.20 outstanding.
Remaining balances are now worked out from the payments and credits actually
recorded, voided payments are excluded, and payments made from an account in a
different currency are converted correctly instead of being subtracted as-is.

`invoices get` and `bills get` now show Amount Due. The line had never appeared.

General ledger grouping is honest about what it accepts. `CAPSULE` was offered and
always rejected by the server, while `CONTACT` and `RELATIONSHIP` worked and were
never mentioned. Grouping a general ledger by capsule is not something the report
supports; read the capsule directly to see its transactions. Fixed-asset summaries
now validate their own grouping options instead of passing an invalid one through.

Download a journal as PDF, and look up your organization's effective exchange rate
for a currency on a date.

## [5.45.0] - 2026-08-28

Updating a record no longer erases the fields you did not mention. Fixed assets,
custom fields and tax profiles are saved as a whole record, so an update that
changed one field was quietly blanking the rest: purchase cost, depreciation
settings, account mappings, and which documents a custom field applies to.
Updates now carry the stored values through, so only what you change is changed.

Tax profile updates work. Every update was rejected, and a rate change appeared
to succeed while doing nothing, because the update was sending its fields under
the names the create call uses. Changing a profile's name or rate now takes
effect. A tax profile's status is read-only and is no longer offered as
something you can set, because no endpoint accepts it.

Ending a subscription works. Setting only an end date failed with a date-format
error about a start date you never supplied.

Importing fixed assets in bulk works. Both the new-asset and transfer paths
failed on every row: the new path needed a purchase-source field the import
never offered, and the date field the reference told you to send does not exist
on that endpoint. Purchase dates and amounts now use the names the import
expects.

Importing bill and invoice line items in bulk works. Every job failed with a
missing-currency error long after it was submitted, because the currency was
being sent under a name the import does not have. A row with no currency is now
rejected immediately and names the row, instead of costing you a round trip to
find out.

Searching organisation users works. Every search that did not name a sort order
was rejected outright, and filtering by name or email was silently ignored, so
you got the whole list back rather than a match, which reads as a valid answer.
Names and email addresses now filter properly, and searching a surname finds
people. Free-text search on tags, contact groups, bank rules and classifiers
works again too.

Updating cash entries and editing classifier classes work; both failed on every
call. Fetching a cash entry now tells you which of its identifiers to use, which
is not the one the create call hands back.

Deleting a finalised invoice, bill, journal or credit note now tells you what
actually happened. These are voided rather than removed, so the audit trail
stays intact, but the result said the record had been deleted. It now reports
whether the record was deleted or voided, and you can ask for a permanent
deletion where that is allowed. Deleting with an identifier that is not valid no
longer reports success.

A mistyped field name on a write is now flagged instead of being dropped in
silence. Previously it was accepted, ignored, and surfaced much later as a
confusing error about missing data.

Dashboard navigation links work. The navigation tools failed on every call in
the published package because a file they read at runtime was missing from it.

Creating a catalog and running the bank reconciliation detail report now
describe the fields they need, instead of leaving you to find them by trial and
error.

## [5.44.1] - 2026-08-23

Internal documentation only. No user-facing changes since v5.44.0.

## [5.44.0] - 2026-08-22

Searching the chart of accounts by account type works again. The list of valid
account types was wrong in 11 of its 12 entries, using plurals like "Operating
Expenses" and listing "Cost of Goods Sold", which is the name of an account and
not a type at all. Any search that used one came back empty with no error, which
looked exactly like the organisation having no such account. The list now carries
all 23 real types, including "Non-current Asset" and "Other Expense", which were
missing everywhere.

Asking what account type Cost of Goods Sold belongs to now gets the right answer.
In Jaz that is Direct Costs, a type of its own, not Operating Expense.

## [5.43.0] - 2026-08-22

Groundwork for Microsoft Copilot Studio. Adding the hosted connector with
**OAuth 2.0 - Dynamic discovery** fails with "Could not discover authorization
server metadata", because Copilot Studio looks for the sign-in details on the
connector's own address rather than where they are published today. Until that
is switched on, the README now documents the one-step workaround: choose
**Dynamic** instead of **Dynamic discovery** and enter the two sign-in URLs.
No change for existing connections.

## [5.42.0] - 2026-08-17

Cash-in and cash-out entries no longer ask for a debit/credit type on each line
(the direction comes from the entry itself), and they accept a contact, which is
what the Deposits screens group by.

The API skill now describes deposits correctly: a deposit is an ordinary
transaction posted to an account flagged for deposits, not a document of its own.
The payment account must be a bank or cash account for bank transfer, cash and
cheque payments, and the deposit drawdown example uses payment method OTHER.
Empty scheduled-transaction lists return consistent counts.

## [5.41.1] - 2026-08-17

Cashflow search by reconciliation status works again. Searching `status:unreconciled`
or `status:reconciled` on cashflow records was sending a field the endpoint does not
have, so the filter was ignored and every record came back.

## [5.41.0] - 2026-08-16

Tag search now works. Filtering by tag on invoices, bills, journals, credit notes,
fixed assets and orders was sending a shape the API does not accept, so the tag was
ignored and the search returned every record instead of the tagged ones.

Filter operator guidance is now correct per field type. The reference previously
listed one combined set, which suggested combinations the API rejects, such as a
range on an amount field or a not-equal on a date.

## [5.40.0] - 2026-08-09

Record a cash adjustment on a payment or refund. Use it for an overpayment or a
rounding difference: the adjustment applies to the bank or cash side only, so the
invoice or bill balance and status still follow the payment amount. An overpaid
invoice stays paid with the excess sitting on the account you choose, and no
credit note is created.

Available when paying an invoice or bill, refunding a credit note, updating a
payment record, and on both bank-statement receipt reconciliations. Not available
on batch payments, and not for settlement-style payment methods that record no
bank movement.

`clio payments update` now accepts `--input`, so a payment update can carry the
nested fee and adjustment objects the flags cannot express.

Corrected the payment update example in the API skill: transaction fees are
objects, not a bare number or a boolean. A bare value is rejected.

## [5.39.3] - 2026-08-07

Internal release: changes to how the email agent stores and recalls a saved preference. No user-facing changes since v5.39.2.

## [5.39.2] - 2026-08-04

Progress messages in chat now read as actions in progress rather than command names: "Bulk saving invoices" instead of "Bulk upsert invoices", "Inviting user" instead of "Invite org user", "Paying invoice" instead of "Pay invoice". Work that runs in the background now says so instead of reporting itself as finished: importing a bank statement, bulk-saving invoices, or scanning a document reads "Submitted for processing" until the job completes. Recovery notices name the action ("Recovering via searching accounts") rather than an internal command name. Applies to Jaz chat and Telegram.

## [5.39.1] - 2026-08-04

Email and chat replies no longer show internal shorthand. A confirmation that read "Created bt from attachment" now names the document you actually get, "Submitted bill for processing", and says submitted rather than created, because extraction runs in the background and the draft appears in your Drafts tab a moment later. The activity record behind those replies also covers far more of what the agent does: paying an invoice or a bill, bulk imports, reconciliations, claim approvals and 67 other actions were previously missing from it entirely. Applying a credit note now reads "Applied", inviting a colleague reads "Invited", and updating an exchange rate reads "Updated currency rate" instead of "Updated currency".

## [5.39.0] - 2026-08-03

Converting a sale order or purchase order into an invoice or bill now saves the new document as a draft for review by default; pass saveAsDraft false (CLI: --finalize) to post it immediately. Status guidance across the docs was corrected to match the platform: a finalized journal reads ACTIVE, and the void status is VOID. Creating a bill with both a recipe and an existing capsule now returns the validation error directly instead of a duplicate warning.

## [5.38.1] - 2026-08-03

The exchange-rate confirmation on foreign-currency documents now names which currency is your organization's base, for example "FX: 1 SGD (your base) = 0.74 USD (applied rate for 2026-04-03)" — so you can tell at a glance which way round the rate was applied without knowing your base currency by heart.

## [5.38.0] - 2026-08-03

Personal access tokens now work fully with the local MCP server: `clio mcp` with a `pat-` token discovers all your organizations at startup (previously the organization list stayed empty and organization-scoped tools refused to run), and can recover on demand if the first lookup hits a brief outage. Connecting also got faster and quieter behind the scenes: the hosted connector confirms your token's access in a single check instead of two.

## [5.37.0] - 2026-08-02

Auto-reconciliation suggestions can be requested as `RECOMMENDATIONS`: every
suggestion type except Magic Match in one faster call. Magic Match, which scans
open transactions and is much slower, is requested on its own. The existing
types work as before. CLI: `clio bank auto-recon --type RECOMMENDATIONS`.

## [5.36.17] - 2026-08-02

Internal test-suite reliability fix (flaky timeouts). No user-facing changes since v5.36.16.

## [5.36.16] - 2026-08-02

The in-app Clio chat assistant now replies in a natural, first-person voice ("I've created the invoice") instead of the old impersonal, command-line phrasing, and it states exactly what it did. Memory capture on chat is also more reliable: preferences are matched by vendor or subject rather than by sender (which a chat has none of). No user-facing changes to the extension since v5.36.15.

## [5.36.15] - 2026-08-02

The hosted email assistant now writes its replies like a person, in the tone configured for your agent, instead of a fixed label:value summary with a "Status" line and a checklist of actions. It still states exactly what it did — every record it says it created or changed really was — just in natural language. No user-facing changes to the extension since v5.36.14.

## [5.36.14] - 2026-08-02

The hosted email assistant now ends each reply that changed your books with a short receipt of exactly what it recorded — one line per document, taken from what actually landed rather than from the wording of the reply. Read-only answers are unchanged. No user-facing changes to the extension since v5.36.13.

## [5.36.13] - 2026-08-02

Internal infrastructure fix: the hosted email assistant's readiness check no longer depends on a live upstream fetch, so a brief upstream blip can't take the service offline. No user-facing changes to the extension since v5.36.12.

## [5.36.12] - 2026-07-31

When you create an invoice, bill or credit note in a foreign currency, the reply now tells you the exchange rate it was actually created with, for example "FX: 1 SGD = 0.74 USD (applied rate for 2026-04-03)". This matters most when you do not supply a rate yourself: your organization's rate for that date is applied automatically, and previously nothing told you which number was used. A rate saved the wrong way round now reads as an obviously wrong figure you can catch before finalizing. Documents in your own base currency are unchanged, and so is everything the command line already told you before a document is sent.

## [5.36.11] - 2026-07-30

When you set or update an exchange rate from an everyday quote ("1 USD = 1.35 SGD") and declare `SOURCE_TO_FUNCTIONAL`, that figure is now sent to the platform exactly as you typed it and recorded in the direction you declared, instead of being converted to its reciprocal first. Your figure is the one stored without rounding, and the opposite direction is derived from it. Listing your rates still shows both. Omitting the direction is unchanged and still means "1 unit of your base currency = N of this currency".

## [5.36.10] - 2026-07-30

Internal cleanup: removed an unused help-center prompt path from the hosted assistant. No user-facing changes since v5.36.9.

## [5.36.9] - 2026-07-30

Internal correctness fixes for the hosted email assistant: it no longer tells you your plan blocks active transactions (it saves drafts for review by design), and two inaccurate developer comments were corrected. No user-facing changes to the extension since v5.36.8.

## [5.36.8] - 2026-07-30

Internal test hardening for currency-rate direction handling. No user-facing changes since v5.36.7.

## [5.36.7] - 2026-07-30

Internal correctness fix for the hosted email assistant's currency-rate handling. No user-facing changes since v5.36.6.

## [5.36.6] - 2026-07-30

Fixed: when the assistant spots that a bill you forwarded is one it has already recorded, it holds the write and tells you. Previously, if that same request then ran long, you could be told documents "may already have been created in your books" and be left to go looking — even though nothing was written. The summary of actions attached to that reply could also list the bill as created. Both now correctly report that nothing was created, and the request is retried normally.

## [5.36.5] - 2026-07-30

Internal deployment and credential-routing fix for the hosted email assistant. No user-facing changes since v5.36.4.

## [5.36.4] - 2026-07-30

Internal deployment wiring for the hosted email assistant. No user-facing changes since v5.36.3.

## [5.36.3] - 2026-07-30

Internal test-suite fix. No user-facing changes since v5.36.2.

## [5.36.2] - 2026-07-30

The contact address for API and developer questions is now build.with@jaz.ai, replacing api-support@jaz.ai across the README, the npm package, the plugin listing and the help centre.

## [5.36.1] - 2026-07-30

Draft journals. Asking the drafts tools to convert a journal used to fail with a bare list of the four types it does accept, which read as "journals cannot be promoted". They can. A draft journal becomes active through `bulk_update_journals` with `saveAsDraft: false`, and the error now says so. Journals have no approval step to route through, and the API reference no longer claims otherwise.

## [5.36.0] - 2026-07-29

The same supplier invoice can no longer be recorded twice without anyone noticing. Forward an invoice to Jaz, forward it again a week later, and you used to get two bills — two entries in payables, two amounts owed, and nothing to tell you they were the same document. There was no check of any kind, and the reference number could not provide one because the assistant was told to invent a fresh timestamped reference whenever the document did not obviously carry one. Every copy therefore arrived looking new.

Before a bill is created, Jaz now looks for one that is already there: same supplier, same date on the document, same currency, same sort of amount. If it finds one, nothing is written. You are shown the bill it found — its reference, date, amount and status — and asked whether the one in front of you is the same document.

It asks rather than refuses, because a second bill from the same supplier on the same day is often entirely real: a split shipment, a second delivery, two identical retainers. Say it is a separate bill and it is recorded normally. Drafts count as matches too, so a document you forwarded an hour ago and have not looked at yet still protects you.

Reference numbers now come from the document. The assistant is asked to read the supplier's own invoice number off the invoice, and to ask you if the document genuinely does not have one, rather than generating something that only looks unique.

**One thing this does not cover.** Sending a document as an *attachment* — a PDF or photo of an invoice, forwarded by email or uploaded — still goes through a separate extraction path where the supplier, amount and date are not yet known at the moment the request is made, so there is nothing to compare. Identical files attached to the *same* email are already collapsed; the same invoice arriving in two different emails is not yet detected. Recording a bill from typed or extracted details is protected; the attachment route is not.

## [5.35.5] - 2026-07-29

Internal reliability work in the hosted email assistant. No user-facing changes since v5.35.4.

## [5.35.4] - 2026-07-29

Bulk journal import documentation now names the right fields. The command help and the API reference still described the natural key as `reference` and the legs array as `entries[]`; both are `journalReference` and `journalEntries[]`. A leg is an account id plus exactly one of a debit or a credit amount, with the unused side omitted.

## [5.35.2] - 2026-07-29

Internal reliability and observability work. No user-facing changes since v5.35.1.

## [5.35.0] - 2026-07-28

Exchange rates stop being a trap. Jaz stores every rate as "1 unit of your base currency = N units of the foreign one". When your base currency is the weaker of the pair, that is the opposite of how the rate is written on a bank statement, so the number people naturally reach for is upside down — and it was accepted without complaint, booking an amount wrong by the square of the rate. One organisation entered a USD 10,000 opening balance and got ₱170.94 instead of ₱585,000.

You no longer have to work out which way round it goes. Give the rate exactly as you have it and say how it reads: `SOURCE_TO_FUNCTIONAL` for "1 USD = 1.35 SGD", `FUNCTIONAL_TO_SOURCE` for a figure taken from your own rate list. Whichever you pick, the assistant now tells you what it understood before anything is saved — "1 base unit = 0.769231 USD (from 1 USD = 1.3 base, inverted for you)" — so a rate entered the wrong way round is visible while the document is still a draft.

Foreign-currency journals work properly. Previously a journal in a currency other than your base could only be created by hand-editing a JSON file; it is now a normal option wherever journals are created.

Listing exchange rates shows the rates. `clio currency-rates list` had been printing a dash in place of every value. It now shows the stored rate and its inverse side by side, each labelled, so there is no ambiguity about which direction you are looking at.

FX revaluation understands payables. The calculator treated every balance as something owed *to* you, so a foreign-currency payable or provision came out with the sign inverted — a strengthening currency was reported as a gain when it means you owe more — and the journal reduced the liability instead of increasing it. Its own documentation had listed intercompany payables and FX-denominated provisions as intended uses the whole time. Add `--position LIABILITY` for those; receivables and deposits need no change.

**Breaking:** the FX revaluation calculator now requires you to state the rate direction. It has always read rates in the opposite direction to the rest of the platform, which meant a rate copied from your rate list produced a valuation that was wrong but looked plausible. Rather than quietly change everyone's answers, `clio calc fx-reval` and the FX revaluation recipe now ask which convention you mean and accept either. Existing commands need `--rate-direction` added; the number itself does not change if you keep the convention you were already using.

## [5.34.1] - 2026-07-28

Cashflow search can now be pointed at a specific bank line. Give it a bank statement entry and it returns the cash records ranked by how well each one matches, so the likely match sits at the top instead of being buried under whatever the date sort produced. You can also narrow a search to direct cash entries only, rather than the whole ledger of payments and journals.

Searches can also express grouped either/or conditions, the same way invoices, bills and journals already could.

## [5.34.0] - 2026-07-28

Clearer errors when a lookup is missing a detail. Asking for something like reconciliation suggestions without saying which entries to look at used to return a bare rejection from the platform, with nothing to act on. Now the assistant is told exactly which detail is missing and where to get it, so it can fetch it and carry on instead of stalling or guessing.

This check already applied when creating or changing records. It now covers lookups too, which is where most of these dead ends happened.

## [5.32.1] - 2026-07-28

Corrects the built-in guidance for bank reconciliation. The reference material still described the older account-wide form of the auto-reconciliation call, which no longer works, so an assistant following it would hit an error rather than return suggestions. It now documents the per-entry form the platform actually uses.

## [5.32.0] - 2026-07-28

**Ask Jaz what it can do, and it will tell you.** A new capability map answers "what can you do" with the real catalogue — every area, how many operations each holds, and what they cover. It works before you sign in, so you can see what you are getting before you commit.

If you have ever wondered why the extension advertises hundreds of tools while your assistant shows 3 or 43, that gap is now explained everywhere it appears. It is packaging, not capability: every install reaches the same operations, and only the shape of the menu changes. Assistants are told this up front, so they stop concluding that something is missing.

Your tool list also reads better. Each entry now carries a plain-English name and the number of operations behind it — "Bank Reconciliation · 12 operations" instead of a bare label — so you can see the depth without opening anything.

## [5.30.3] - 2026-07-24

Agents now record judgment-journal entries (jots) more consistently. Every surface — chat, email, the connectors, and the CLI — teaches the same rules for how serious a call is (the same severity anchors the platform itself scores with), which kind of judgment it is, and how tightly to write it, so the journal reads the same no matter which agent wrote the entry.

## [5.30.2] - 2026-07-24

The npm package page now covers Jaz Kit. The CLI README was rewritten cleaner and better structured, with a dedicated Jaz Kit section, so anyone who installs `jaz-clio` finds the workspace layer where they look for it.

## [5.30.1] - 2026-07-24

Internal release automation update. No user-facing changes since v5.30.0.

## [5.30.0] - 2026-07-24

**Clio Kit is now Jaz Kit, and its commands are `/jk-*`.** "Clio" is the CLI's name, not something an accountant recognises; Jaz is the product they use. The command that sets up a company is `/jk-setup`, running a close is `/jk-close`, and so on — eleven `/jk-*` commands, with `/jaz-*` still running the individual workflows.

**Keys now live with the company.** Each company's folder holds its own key in a gitignored `.env`. A Jaz API key is scoped to one company, so the folder you open is the company you work on — no profiles, no labels, nothing to switch, no way to write to the wrong books once a folder's own key checks out. Setup guides you to paste the key straight into the file (never through chat); everything else reads it from there. On a Mac that syncs Documents to iCloud the key syncs too — setup says so once, and you can keep keys off the cloud by pointing `JAZ_KIT_HOME` elsewhere.

## [5.29.2] - 2026-07-22

Fiscal year end is now recorded in full ("31 December") rather than the `31-12` form the API returns. Year-end and quarter closes resolve their date range from that field, and the short form is ambiguous — `01-12` could be read two ways.

## [5.29.1] - 2026-07-22

Renamed `/clio-init` to `/clio-setup`. "Init" is programmer shorthand; nobody setting up their books thinks of it that way. Same command, same behaviour — run it once to set up, run it again to add another company.

## [5.29.0] - 2026-07-22

**Clio Kit — run your practice from the terminal.**

A close is not one conversation. Month-end runs eighteen steps over one to three days, and if you serve eight clients you run it eight times with eight different sets of bank accounts, materiality thresholds, and recurring accruals. Clio Kit gives each organization a folder that remembers all of it.

```
/clio-init                  set up the kit, connect an organization
/clio-open acme             load its context, verify the connection
/clio-close 2026-06         run the close — resumable across sessions
/clio-review                approve the drafts waiting on you
/clio-status                every organization, what's due, what's pending
/clio-exit                  journal the session, sweep scratch
```

Plus `/clio-keys`, `/clio-policy`, `/clio-teach`, `/clio-save`, and `/clio-help`. `/jaz-*` runs a workflow; `/clio-*` runs your practice.

**What it remembers.** Each organization gets an `ORG.md` holding the things a close otherwise stops to ask for every time — bank accounts, materiality threshold, recurring accruals and how each is estimated, fiscal year end, filing frequency. Onboarding reads most of it from your ledger and asks you to confirm, rather than interviewing you about facts Jaz already knows.

**What it protects.** Everything is created as a draft, and every record carries a link into Jaz, so you review in the interface and finalize when you're ready — nothing posts live behind you. Interrupted closes resume exactly where they stopped, and any step that was mid-write when a session ended is verified against the ledger before it is retried, so a crash never doubles a journal. The period lock only moves after the review queue is empty and you explicitly confirm.

**Where keys live.** Not in the workspace. They stay in the CLI's credential store, and the folder holds only a label pointing at one. That is what makes the kit safe to keep in Documents, back up, or share with colleagues through a private git repository.

Multi-organization work needs the CLI (`npm i -g jaz-clio`); a single organization works through MCP tools alone. In Codex CLI, Cursor, and Copilot — which have no slash commands — the same flows trigger from plain requests like "open acme" or "close the books for June". Windows is supported by design but not yet verified.

Start with `/clio-init`.

## [5.28.1] - 2026-07-22

Slash commands now ship with the plugin. If you installed Jaz through the Claude Code marketplace, `/jaz-recon`, `/jaz-gst`, `/jaz-payment-run` and the other seven are available immediately — previously they reached only people who installed the `clio` CLI from npm. Nothing to do: update the plugin and type `/` to see them.

## [5.28.0] - 2026-07-22

Focused the slash commands on the jobs that have real steps to follow. Seven commands are retired — four were thin wrappers you never needed (just ask for what you want, and the agent uses the same tools), and three period-close commands are being replaced by a single close command that remembers where you left off.

| Retired | Use instead |
|---------|-------------|
| `/jaz-api` | Ask directly — "create a bill for Acme, $1,200, due 30 June" |
| `/jaz-report` | Ask directly — "trial balance as at 30 June" |
| `/jaz-calc` | Ask directly — "depreciate a $50k asset over 5 years" (or `clio calc <name>`) |
| `/jaz-recipe` | Ask directly — "set up the prepaid insurance" (or `clio ct <recipe>`) |
| `/jaz-month-end` | `/clio-close 2026-06` |
| `/jaz-quarter-end` | `/clio-close 2026-Q2` |
| `/jaz-year-end` | `/clio-close FY2026` |

The ten remaining commands are unchanged: audit-prep, credit-control, doc-collect, fa-review, gst, migrate, payment-run, recon, supplier-recon, tax-sg. Every close playbook, calculator, and recipe is still available in full through the skills and the `clio` CLI — only the command shortcuts changed.

## [5.25.11] - 2026-07-21

- More internal groundwork for progressive memory (feature-flagged off): a saved preference can now carry how strongly it should steer the agent, and a background pass can fold near-duplicate saved preferences into a single instruction. No user-facing changes since 5.25.0.

## [5.25.10] - 2026-07-21

- Internal groundwork for the chat agent's progressive memory (feature-flagged off). No user-facing changes since 5.25.0.

## [5.25.0] - 2026-07-20

- Internal groundwork for the email agent's progressive memory (feature-flagged off). No user-facing changes since 5.24.16.

## [5.24.15] - 2026-07-16

- Rejecting a judgment entry with a rollback now describes the outcome as landing asynchronously. `clio jots dispose` and the skill docs no longer say restores run immediately; a REJECT records right away and, if a rollback was requested, the per-record outcomes land on the entry as each write is restored, readable through `recall`. A partial outcome shown on `dispose` means the rollback is still in progress.

## [5.24.14] - 2026-07-13

- Rejecting a judgment entry now shows what happened to the work behind it. When a rejected entry's linked writes were rolled back (done from the review surface in the dashboard, where restores run immediately), `clio jots dispose` displays the recorded per-record outcome: restored (and to which version), changed since the agent worked on it and left untouched, created by the agent with nothing earlier to restore, or outside the rollback rails. `recall` carries the same outcome on each disposition in `--json` output. Partial results are shown honestly - each record restores independently.
- Repeating a REJECT on an already-rejected entry now replays the original decision instead of stacking a duplicate, and brings its recorded rollback outcome along.
- Clearer guidance when an agent credential tries to ENDORSE or REJECT: those decisions need a signed-in person, and the command now says so and points to `--verb FLAG` instead of showing a generic permission error.

## [5.24.13] - 2026-07-13

- Judgment journal recall gains two facets. `clio jots recall --first-party` keeps only entries written by Jaz-operated agents (the origin is stamped by the server, never self-reported), and `--pinned` keeps only the entries the journal pins to the top: critical calls and deliberately withheld writes. The `recall` tool accepts the same `firstParty` and `pinned` filters, each also accepting false to show only the other side. Entries recorded before origin stamping began count as not first-party; none are hidden.

## [5.24.12] - 2026-07-13

- Help center search now works the same as always with no Jaz account needed. Behind the scenes it is served live rather than shipped inside the extension, so answers stay current and the download is smaller. No change to how you use it.

## [5.24.11] - 2026-07-12

- Recalling judgment entries now shows when the server tidied an entry as it was recorded. A judgment logged without a type is kept under a neutral type (NOTE), and `recall` now notes that adjustment, so a tidied entry is distinguishable from one recorded that way on purpose. Entries recorded cleanly carry no such note.

## [5.24.10] - 2026-07-12

- From the command line you can now record the judgment behind a write inline: add `--jot "<one line>"` to any write command (create, update, delete, pay, finalize, apply-credits, refund, discard, sell, and more) and the reason rides along with that action into the judgment journal — no extra command. Prefix a type for precision, e.g. `--jot "MATCH: same supplier, different reference"`. When you run a write without `--jot`, Clio prints a one-line reminder to record the judgment behind it; silence the reminders with `JAZ_JOTS_NUDGES=0`.

## [5.24.9] - 2026-07-12

- Judgment journal reliability: a judgment recorded without a stated type is now kept under a neutral type instead of being dropped, so no judgment call is lost. Two more high-stakes bulk actions now correctly mark their judgment as critical: promoting a batch of drafts to active, and rolling back a recipe's scheduled entries. Those calls surface at the top of `recall` where they belong.

## [5.24.8] - 2026-07-12

- Judgment journal fidelity: a judgment recorded alongside a payment, deletion, or finalize action now correctly marks that action's role, so those high-stakes calls are treated as critical and surface at the top of `recall` where they belong. The guidance also spells out two cases: accepting or rejecting an inbound external document (an e-invoice a counterparty sent) is a finalize decision, and a deliberate decision not to post something is a recovery, not a deviation.
- Fixed a crash when listing an empty result set with `--all` (for example `clio jots recall --all` on an organization with no entries yet). Empty results now return cleanly.

## [5.24.7] - 2026-07-12

- Internal test-harness update: the integration smoke suite now treats the judgment-journal section as a strict gate now that its routes are live. No user-facing changes since 5.24.6.

## [5.24.6] - 2026-07-12

- Agents now learn the judgment journal earlier. The operating rules that set up a personal agent (Claude Code, Codex, Cursor, and similar) now explain what a jot is, the one rule for when to record a judgment call, and how to recall a prior judgment before repeating it. The same short guidance is given to Jaz's own dashboard-chat and email agents, so they record a judgment call and its basis at the moment it is made. Recording a judgment stays optional and never delays a reply.

## [5.24.5] - 2026-07-12

- Judgment journal polish: the optional judgment note that rides a write action now asks for a line only when the action involved a real judgment call (which account, which match, an assumption, a risk accepted, a deviation), and says to skip it for mechanical actions. A write that times out now also suggests recording a deliberate non-retry, matching what a failed write already does. Set `JAZ_JOTS_NUDGES=0` to turn these reminders off.
- From the command line you can now point `clio` at a non-production Jaz API for a single run by setting `JAZ_API_URL`. It applies only to direct API-key sessions and defaults to production when unset.

## [5.24.4] - 2026-07-12

- Internal efficiency update: recalling judgment entries with `--all --stats` now requests the full-result disposition aggregate once per run instead of recomputing it on every paginated page. Results are identical. No user-facing changes since 5.24.3.

## [5.24.3] - 2026-07-11

- Internal quality-harness update: adds evaluation rubrics and a measurement report for the judgment journal. No user-facing changes since 5.24.2.

## [5.24.2] - 2026-07-11

- The accounting playbooks now mark their judgment moments. The month-end close, bank reconciliation, and payment run playbooks (and the transaction recipes) note exactly where to record a judgment entry (deferring bills at a cash gate, archiving a suspected duplicate, accepting a close variance, resuming after a failed run), so the call and its basis land in the organization's judgment journal at the moment the decision is made.

## [5.24.1] - 2026-07-11

- The judgment journal now introduces itself where it matters: the first write action of a session notes that the organization keeps a judgment journal, a failed write suggests recording a deliberate non-retry decision, and every write operation carries a one-line reminder to record judgment calls (jot field or jot tool). Set `JAZ_JOTS_NUDGES=0` to turn these reminders off.

## [5.24.0] - 2026-07-11

- Judgment notes now ride the action itself: every create, update, delete, and other write operation on the hosted connector surface accepts an optional `jot` field. Record the judgment behind an action in one line on the call you are already making (for example "MATCH: treated as distinct from the earlier bill because the references differ") and it lands in the organization's judgment journal, linked to the records the action touched. A jot never blocks or slows the action it rides on, and `recall` finds it later.

## [5.23.0] - 2026-07-11

- New judgment journal: record the judgment calls behind your books with the `jot` tool, capturing the decision, the basis, the alternatives ruled out, and the records it touched. Look up prior judgments and precedents with `recall` (filter by record, kind, severity, review status, time range, or freetext). Also from the command line: `clio jots create`, `clio jots recall`, and `clio jots dispose` for review verdicts (flag / reject / endorse).

## [5.22.0] - 2026-07-10

- Dashboard navigation is now one `navigate` tool: call it with no destination to discover where you can go (screens and record views, filterable by keyword), then pass the destination key to get the deep link — one tool instead of two, with a leaner agent context. The previous tool names (`find_dashboard_destinations`, `get_dashboard_url`) keep working as aliases, so existing integrations are unaffected.

## [5.21.0] - 2026-07-10

- The agent now runs on OpenAI's GPT-5.6 Terra model (chat, email, and Telegram surfaces). Stronger reasoning and a much larger working context, at roughly half the input cost of the previous model.

## [5.20.45] - 2026-07-09

- Internal release automation update. Hardens the post-deploy fire smoke suite (crash-proofs a `set -e` footgun that could abort a whole run, and stops counting async-extraction slowness / GitHub rate limits as test failures). No user-facing changes since 5.20.43.

## [5.20.43] - 2026-06-30

- When setting up claims, the assistant now points straight to the fix instead of a raw error: a claim type needs an expense account, an employee must bind to the right team-member account, and on a tax-inclusive policy every claim line needs a tax category — each now comes with a one-step suggestion to resolve it.

## [5.20.42] - 2026-06-30

- Snap an expense receipt and it files to you automatically — no extra step to say who it's for. To file on someone else's behalf, name the employee (`clio claims from-attachment --employee`); a claims manager/admin can do that.
- A claim now needs a reference before it can be submitted (drafts still save without one).
- Payout search now includes gateway disbursements alongside direct book entries.
- Removed the employee "default approver" field — an employee's approver now comes from their claim profile.

## [5.20.41] - 2026-06-29

- Documentation polish: the README reference catalog now lists the claims, orders, bank-rule, and search references, and the copy is standardized on "agent". No user-facing product changes since 5.20.40.

## [5.20.40] - 2026-06-28

- Removed the claim-profile digest-email toggle (`digestEmailEnabled`, the `--digest-email` flag on `clio claim-profiles`). The setting is being retired from the product, so it's no longer exposed via the assistant, the CLI, or search filters.

## [5.20.39] - 2026-06-28

- Internal documentation update — the CLI command reference now covers the employee-claims commands (claims, employees, claim-types, claim-profiles, posting-rules). No user-facing product changes since 5.20.38.

## [5.20.38] - 2026-06-28

- Create an expense claim directly, without a receipt to attach. The new `create_claim` (and `clio claims create`) files a claim from the details you give — employee, vendor, amount, line items — and either saves it as a draft or validates and submits it in one step.

## [5.20.37] - 2026-06-28

- The assistant now tells a vendor bill apart from your own expense claim and routes each correctly. A receipt for something you paid out of pocket becomes a reimbursement claim filed to you (it knows who you are and what you're allowed to do), while a supplier's invoice becomes a bill — no more treating an employee expense as a vendor bill.

## [5.20.36] - 2026-06-28

- The assistant can now look up your own profile — who you are, the employee record linked to your login, and which areas you have access to — so it can act on your behalf, like filing an expense claim for you and knowing whether a receipt should become a bill or a claim.

## [5.20.35] - 2026-06-28

- File an expense claim straight from an emailed receipt. `create_claim_from_attachment` (and `clio claims from-attachment`) now accept the email body itself or raw HTML — not just a file or a link — so a receipt that arrives in an email becomes a draft claim with no manual re-keying, the same way bills already work.

## [5.20.34] - 2026-06-28

- Create an expense claim straight from a receipt on your computer (not just a link): the new `--file` option uploads a local PDF, photo, or scan and the assistant extracts a draft claim from it.

## [5.20.33] - 2026-06-28

- Manage your employees (expense-claim members) end to end: add, edit, search, and archive them, look up reimbursement balances owed, link an employee to a login user, and bulk-import a whole roster from a sheet (preview the rows first, then import).

## [5.20.32] - 2026-06-28

- Close the loop on expense claims. The assistant can now preview and post approved claims into journal entries, record employee reimbursements and advances as books entries, and look those payouts up. It can also create a claim straight from a receipt link — scan the document and a draft claim appears. (Recording books entries only — no money is moved out.)

## [5.20.31] - 2026-06-28

- Work employee expense claims end to end. The assistant can now find claims (by status, employee, vendor, reference, date, or amount), edit a draft's line items and details, and move a claim through its lifecycle — submit, approve, reject, cancel, unpost, or delete — with the same rules your team sees in the app. It can also action many claims at once (bulk submit, approve, reject, cancel, or delete), which runs in the background and hands back a job you can track.

## [5.20.30] - 2026-06-27

- Set up your expense-claim configuration from the assistant or CLI: create and manage claim types (expense categories), claim profiles (per-employee approval and spend-limit policies), and posting rules (how approved claims group into journal entries).

## [5.20.29] - 2026-06-25

- When the agent files a whole folder or batch of documents, it now replies right away that the drafts are being prepared and will appear in your Drafts as they finish, instead of pausing on a long completion check that — on a big batch — could look like an error even though everything succeeded. The drafts are created exactly as before; only the wait-and-report behavior changed.

## [5.20.28] - 2026-06-25

- Hand the agent a whole folder of paperwork and it sorts and files it for you. Paste a Dropbox, Google Drive, or OneDrive folder share link (or a .zip of mixed documents) and the agent now classifies each file into invoices, bills, credit notes, and bank statements, then creates the drafts. Previously it asked you to paste each file link one at a time. Single documents work exactly as before.

## [5.20.27] - 2026-06-24

- Adds a read-only `clio resolve <account|contact|bank|tax-profile> <name>` command that returns the resourceId for a name (the same lookup the agent uses), and routes the post-deploy smoke test through it so test and product share one resolver. Also makes the smoke fixtures durable so the shared test sandbox stops accumulating undeletable accounts. No change to existing extension behavior.

## [5.20.26] - 2026-06-24

- Internal release automation update. Hardens the post-deploy smoke test's bank-account-by-name guard against accumulated test-data drift in the shared fire sandbox. No user-facing changes to the extension since v5.20.25.

## [5.20.25] - 2026-06-23

- Internal release. Fixes a post-deploy smoke test (account lookup by name) and hardens it against test-data drift. No user-facing changes to the extension.

## [5.20.24] - 2026-06-23

- Internal release. Fixes a streaming failure in the hosted agent service where replies died mid-response (`Premature close`) on Node 22 — the OpenAI client now uses the platform's native fetch instead of node-fetch. No user-facing changes to the extension.

## [5.20.22] - 2026-06-22

- More on-hand for the agent: it can now manage catalogs (named groupings of your products/services), browse your saved report templates, and move transactions from one capsule to another. The bank-rule help also now explains column-based mapping in full (how a statement column drives the account, tax, classifier, contact, or tag).

## [5.20.21] - 2026-06-22

- The agent can now look up a few more things on its own: which features your organization has enabled, your account classifications, and your purchasable items — handy when it's helping you set up accounts or purchase documents.

## [5.20.20] - 2026-06-22

- When setting up a bank reconciliation rule, the agent now understands column-based mapping — pulling the amount, account, tax, classifier, contact, or tags for each row from a column in your bank statement, instead of a single fixed value.

## [5.20.19] - 2026-06-19

- ChatGPT and Claude connectors now reliably create bills and invoices instead of getting stuck. When you attach an invoice or bill, they reach for AI extraction and create the draft for you, and they no longer claim a tool is missing when it isn't. For documents that are still being prepared, they tell you it's on its way to your Drafts rather than inventing a link.

## [5.20.18] - 2026-06-18

- Links in email and chat replies now point somewhere real. When a document you send is still being prepared in the background, the reply tells you it's on its way and takes you to your Drafts tab — instead of a "review draft" link that could land on a missing page. Replies also include a link only when it's the useful next step, not on every message.

## [5.20.17] - 2026-06-17

- Forwarded receipt and invoice emails now reliably create a draft from the original document — including when you reply later to confirm (e.g. "just create it"). Previously a follow-up reply could lose the forwarded document and fall back to reading the email text, producing an inaccurate draft.

## [5.20.16] - 2026-06-17

Internal release. No user-facing changes since v5.20.15.

## [5.20.15] - 2026-06-17

Internal release. No user-facing changes since v5.20.14.

## [5.20.14] - 2026-06-15

- Clearer setup field for your Jaz API key: the hint now shows you can paste a personal access token, or several API keys separated by commas to connect multiple organizations.

## [5.20.13] - 2026-06-12

- Connector icon sourced from high-resolution design asset for sharper rendering.

## [5.20.12] - 2026-06-12

- Connector icon now uses a transparent background for clean rendering in dark-mode UIs.

## [5.20.11] - 2026-06-12

Internal release. No user-facing changes since v5.20.10.

## [5.20.10] - 2026-06-12

- Updated connector description.

## [5.20.9] - 2026-06-12

- Smarter dashboard deep links: destination search understands everyday transaction vocabulary (invoice, bill, credit note), and an empty lookup now suggests broader product-area terms to retry with — so the agent lands on the right dashboard page or record link instead of giving up.

## [5.20.8] - 2026-06-11

- Sturdier tool definitions: every write tool's parameters are now checked against the platform API schema in CI, so enum values and required fields can never silently drift out of date.

## [5.20.7] - 2026-06-11

Internal type-safety and test hardening. No user-facing changes since v5.20.6.

## [5.20.6] - 2026-06-11

- Microsoft 365 Copilot support: connect Jaz to a Copilot Studio agent through the hosted connector. OAuth sign-in, no install. The README documents the full setup, plus the local VS Code path for the Microsoft stack.

## [5.20.5] - 2026-06-11

- Documentation refresh: accurate tool and capability counts, leaner and cleaner READMEs.

## [5.20.4] - 2026-06-11

Internal release. No user-facing changes to the extension since v5.20.3.

## [5.20.3] - 2026-06-10

- Tool search understands natural phrasing better: filler words no longer skew results, so requests like "take me to reports" or "share a link to this" reliably surface the navigation tools.
- The bundled agent skills now document dashboard deep links end to end — coding agents build links with the navigation tools instead of guessing URLs.

## [5.20.2] - 2026-06-10

- Deep-link destination discovery recovers from no-match searches: when a term like "card details" finds nothing, it now suggests retrying with broader product-area terms ("billing", "settings") instead of returning an empty result.

## [5.20.1] - 2026-06-10

Internal release automation update. No user-facing changes since v5.20.0.

## [5.20.0] - 2026-06-10

- Get a direct link to anywhere in Jaz. Ask for a report, a list, or a specific record — a sale, a bill, a credit note — and get back a URL that opens it straight away, pointed at the right organization.

## [5.19.0] - 2026-06-09

- Aged receivables and payables now return a compact aging-bucket summary by default; ask for the per-contact breakdown to dig in.
- Steadier lookups by name or number — a name or reference is searched for, not mistaken for an internal id.
- Clearer numbers — negatives show in parentheses.

## [5.18.3] - 2026-06-07

Internal test-suite hardening. No user-facing changes since v5.18.2.

## [5.18.2] - 2026-06-07

Internal release. No user-facing changes since v5.18.1.

## [5.18.1] - 2026-06-06

Use Jaz in Claude and ChatGPT with no install. Add the hosted connector at `https://mcp.jaz.ai/mcp` as a custom connector and sign in with your Jaz account — no API key to set, and one sign-in reaches every organization you belong to. The docs now cover this remote-connector path alongside the local install options.

## [5.18.0] - 2026-06-06

Reconciliation review at a glance. Auto-reconciliation suggestions can now include the bank line — its date, amount, and who it's with — right next to the bill or invoice it matches, so you can confirm a match without opening each one.

## [5.17.1] - 2026-06-06

Sharper tool search. When you search for a specific operation (for example "invoices download"), the exact tool now surfaces first instead of the generic list — a keyword that points to one tool outweighs the namespace name that every tool in the group shares.

## [5.17.0] - 2026-06-05

Drop a whole folder, ZIP, or share link of mixed accounting paperwork and let the agent sort and file it for you. Three new capabilities, available to the CLI, the MCP tools, and the AI agent:

- Auto-sort a pile of documents. Point it at a folder, a .zip, or an https link (a direct file/zip URL, or a Dropbox / Google Drive / OneDrive share) and it classifies every file into invoices, bills, customer and supplier credit notes, and bank statements, without creating anything yet, so you can review the breakdown first.
- Extract the whole batch in one go. Confirm, and it sends each document to AI extraction (bank statements imported as statements, everything else as draft transactions), skipping duplicate files automatically. A merged PDF that holds several documents is split apart on the way in.
- Wait for the results. A new step polls the extraction jobs and reports when each document's draft is ready, or why it failed, so a long batch finishes cleanly instead of leaving you guessing.

## [5.16.4] - 2026-06-05

Fixed AI document-extraction status checks hanging. `clio magic status --wait` (and any flow that waits for extraction to finish) used to wait the full timeout instead of noticing when a document had finished extracting. It now recognizes completed, failed, and partially-completed workflows correctly, and checks them all in a single batched request.

## [5.16.3] - 2026-06-05

Reading rows from an attached spreadsheet now works reliably. Excel (.xlsx) attachments parse correctly, and multi-sheet workbooks are handled cleanly: a blank cover page is skipped to the first sheet that has data, and if a sheet's header row is malformed you get a clear message listing the available sheets — rather than rows being read from the wrong sheet. CSV attachments are unchanged.

## [5.16.2] - 2026-06-05

Documentation cleanup. The agent's API reference no longer lists a set of bulk-update and legacy search endpoints that have been retired from the platform, so the agent won't surface or attempt calls that are no longer available. Everyday accounting commands and behavior are unchanged.

## [5.16.1] - 2026-06-04

Chart of accounts period locks can now be removed, not just set. Building on 5.15.0 (which added setting a lock date when you create or update a ledger account), you can now clear an account's lock date to re-open that period for editing. Setting and keeping lock dates is unchanged.

## [5.16.0] - 2026-06-04

Focused the agent toolset on core Jaz accounting operations. The period-close and operational job checklists (month-end, quarter-end, year-end, bank reconciliation, GST/VAT, payment run, credit control, supplier reconciliation, audit prep, fixed-asset review, document collection, statutory filing) now run through the jobs skill and the `clio jobs` command instead of standalone tools. The local practitioner-workspace scaffolding tools have been retired. Everyday accounting tools (invoices, bills, journals, payments, reconciliation, recipes, reports) are unchanged.

## [5.15.0] - 2026-06-04

Two improvements to everyday bookkeeping. Chart of accounts now supports period lock dates: set a lock date when you create or update a ledger account to block recording or changing transactions on or before that date, and the lock date is kept intact when you rename the account. And creating invoices, bills, and credit notes no longer requires a contact up front — save the document now and assign the customer or supplier later.

## [5.14.4] - 2026-06-03

More results per lean search. Because the compact summary rows are far smaller, the agent now fetches up to 50 of them per page by default (was 20) on the supported entities — more coverage in a single call, fewer back-and-forth round trips. Full-detail searches still default to 20, and an explicit limit always wins.

## [5.14.3] - 2026-06-03

The compact `view` option is now consistent across every surface. The CLI gains `--view lean` on `search` and `list` for the supported entities (invoices, bills, contacts, items, journals, customer/supplier credit notes, sale/purchase orders) — summary rows for a quick scan, defaulting to full as before. The agent skill docs now spell out the page-then-drill pattern (search lean to find a record, then read it in full).

## [5.14.2] - 2026-06-03

Lighter list tools too. The compact-by-default behaviour added for search now also applies to the list tools that have a summary view (list_invoices, list_bills, list_contacts, list_items, list_journals, list_customer_credit_notes, list_supplier_credit_notes): they return summary rows by default and drill into the full record on demand. Pass view "full" for complete rows.

## [5.14.1] - 2026-06-03

More reliable handling of large search results. When a search or list result is too big to return in full, the agent now drops whole records from the end (and notes how many) instead of cutting off mid-record. The result stays readable, so the agent can still act on what it got and knows to narrow the search.

## [5.14.0] - 2026-06-03

Faster, lighter search. The agent's search tools (search_invoices, search_bills, search_contacts, search_journals, and the rest) now return a compact summary row per result by default: the key fields needed to find a record (id, reference, status, date, contact, amount), then drill into the full record on demand with its get tool. This cuts the data each search pulls by roughly 10x, so the agent answers "find the unpaid invoice for Acme" style questions faster and at lower cost. Pass view "full" on a search when you want complete rows up front.

## [5.13.12] - 2026-06-03

Internal release. No user-facing changes since v5.13.11. (Smoke test + jaz-api skill docs updated to track an upstream Orders change: a sale-quote / purchase-request `orderState` is now an order+invoice rollup — `PARTIALLY_ORDERED` while a confirmed order is not yet fully invoiced/billed, then terminal `FULLY_INVOICED` / `FULLY_BILLED`; the old `FULLY_ORDERED` value was retired. Test and documentation accuracy only.)

## [5.13.9] - 2026-06-02

Internal release automation update. No user-facing changes since v5.13.8. (Excludes local-only filesystem tools — the `practice` practitioner-workspace scaffolding — from the hosted mcp.jaz.ai connector surface, where they'd run against the server rather than the user. They remain available on the Claude Code / desktop-extension surface. Hosted/connector only.)

## [5.13.8] - 2026-06-02

Internal release automation update. No user-facing changes since v5.13.7. (Adds the directory-grade "namespace mode" for the hosted MCP connector at mcp.jaz.ai — ~37 resource-scoped namespace tools, generated from the registry, that keep all ~300 operations reachable within the ChatGPT/Claude connector tool budgets and review rules. Hosted/connector surface only; Claude Code and the desktop extension keep the existing meta-tool surface.)

## [5.13.7] - 2026-06-02

Internal release automation update. No user-facing changes since v5.13.6. (Corrects the MCP flat-mode tool annotation `openWorldHint` — it now reflects whether a tool reaches a party outside the organization's own Jaz data, defaulting false for the closed bookkeeping domain, instead of being hardcoded true. Affects the hosted/flat MCP surface only.)

## [5.13.6] - 2026-06-02

Internal release automation update. No user-facing changes since v5.13.5. (The hosted MCP endpoint now resolves the organization from the OAuth token instead of requiring a request header, so a remote connector forwards only the bearer. Daemon/infrastructure only.)

## [5.13.5] - 2026-06-02

Internal release automation update. No user-facing changes since v5.13.4. (Adds the public-hosting layer for the remote MCP endpoint — DNS-rebinding Host allowlist, per-IP rate limit, and the K3s manifests/workflow for mcp.jaz.ai. Daemon/infrastructure only, not part of the desktop extension.)

## [5.13.4] - 2026-06-02

Internal release automation update. No user-facing changes since v5.13.3. (Adds a hosted MCP Streamable-HTTP endpoint to the serve daemon — groundwork for remote connectors, not part of the desktop extension.)

## [5.13.3] - 2026-06-01

### Smarter help-center search (opt-in)

`search_help_center` now does hybrid retrieval (semantic + BM25) when `CLIO_HELP_CENTER_OPENAI_API_KEY` is set, finding articles whose meaning matches your question even when wording doesn't. BM25 lexical search continues to work unchanged for users who don't opt in.

## [5.13.2] - 2026-06-01

### Safer multi-organization handling

When you connect more than one organization and the list cannot be loaded for a moment, the agent now declines organization-specific actions with a clear message instead of risking the wrong organization. A brief hiccup loading your organizations no longer drops the ones it already knows about.

## [5.13.1] - 2026-06-01

### Personal access tokens now authenticate

Personal access tokens (the `pat-…` keys for multi-org access) were rejected because of a prefix mismatch, so they never worked. They now authenticate correctly — set one as your `JAZ_API_KEY` just like a `jk-…` key.

## [5.13.0] - 2026-05-31

### Turn a quote or order into an invoice or bill in one step

You can now convert a sale quote or sale order straight into an invoice, and a purchase request or purchase order straight into a bill. The line items, contact and amounts carry over, and you can set the new document's reference, dates, payment terms and notes. Each conversion creates a brand-new invoice or bill — it doesn't move or consume the original — so you can review it before anything posts.

### Order attachments, line-item search, and more PDF downloads

- Attachments now work on sale quotes, sale orders, purchase requests and purchase orders — not just invoices and bills.
- A new line-item search finds individual order lines across your quotes and orders (by description, account, amount, open/closed state, or date) — handy for questions like "what's still open for this customer".
- You can now download a bill or a supplier credit note as a PDF, alongside the existing invoice and customer-credit-note downloads.
- When you build an invoice or bill yourself, you can link it back to the originating order for a clean paper trail.

## [5.12.2] - 2026-05-31

Internal release automation update — a CI guardrail that detects when the Jaz API surface changes underneath the tools. No user-facing changes since v5.12.1.

## [5.12.1] - 2026-05-31

### Removed two tools that never worked

Two tools pointed at API endpoints that don't exist, so they always failed: converting a message to a PDF and fetching extracted table data from an attachment. They've been removed (along with their `clio reports pdf` and `clio attachments table` commands) so the agent no longer offers actions that can only error out — plus an unused internal inventory-search helper that was never exposed as a tool. Reading tabular files still works via the spreadsheet reader, and document extraction still works via the attachment/Magic flow.

## [5.12.0] - 2026-05-31

### Customize the text a recipe generates

When you trigger an IFRS recipe (prepaid amortization, deferred revenue, loan, lease, accrual & reversal), you can now customize the text it produces — the capsule title and description, the label and description on each scheduled entry, the journal-line memos, and the schedule reference. Change only the parts you want; everything else keeps its default wording. Preview a recipe first to see which text it lets you edit and confirm your changes before anything posts.

### New commands to work with recipes directly

A new `capsule-recipes` command group lets you list the available recipes, inspect a recipe's inputs and editable text slots, preview the full schedule before posting, and resume or roll back a recipe run.

## [5.11.2] - 2026-05-30

### Searching quotes and orders works

Searching sale quotes, sale orders, purchase requests, and purchase orders — by status, contact, date, amount, or reference — now returns results reliably. A server-side issue had been causing these searches to fail; that is fixed, and the agent guidance now reflects that order search is fully available alongside list and get.

## [5.11.1] - 2026-05-30

### More report types deliver as real files

When you ask the agent for a report file ("send me the trial balance as Excel", "the P&L as a PDF"), the right file lands in the channel instead of inline data. Coverage now spans the full set of analytical, financial, and audit exports — trial balance, balance sheet, profit & loss, cashflow, AR/AP aging, customer/supplier/product summaries, anomaly analyses, statement of account, tax ledger, equity movement, bank reconciliation, fixed assets, and journal summary, among others.

PDF output is now supported for balance sheet, profit & loss, trial balance, and cashflow. All other reports continue to deliver as XLSX.

### Inviting and updating administrators works end-to-end

Inviting a teammate with admin access — or moving an existing user to admin or revoking their access on a specific module — used to fail with a confusing validation error. Both flows now go through cleanly from the agent and from `clio org-users invite` / `clio org-users update`.

## [5.11.0] - 2026-05-30

### Sales orders and purchase orders

Full support for the documents that come before an invoice or a bill: **sale quotes**, **sale orders**, **purchase requests**, and **purchase orders**. Create, view, search, update, and move them through their lifecycle (accept a quote or request, confirm an order, void, delete).

A sale order can be raised from an accepted quote, and a purchase order from an accepted request — the link is kept, and the quote/request shows how much of it has been ordered. The agent guides you through the right order of steps (e.g. accept the quote before raising the order) and explains the fix when something is out of sequence. The full command set, including bulk actions, is available in the CLI under `clio sale-orders` and `clio purchase-orders`.

## [5.10.1] - 2026-05-29

### Read invoice / bill rows directly from CSV and Excel attachments

When a user shares a CSV or Excel attachment for bulk action — exchange rates, opening balances, account mappings — the agent can now read rows directly via `read_spreadsheet_rows` instead of asking the user to paste them. Pagination (`offset`, `limit`), multi-sheet workbooks (`sheetIndex` + `availableSheets`), and presigned S3 URLs are all supported. CSV cell precision is preserved (financial decimals, leading-zero codes, FX trailing zeros).

### Inbound-email body as a transaction source

When an invoice or bill sits in the email body itself (no file attached), the agent creates the draft directly from the body — no copy-paste, no file step. Works alongside the `html` parameter from 5.10.0 (which other channels still use).

### Safer attachment URL fetching

SSRF guard + bounded streaming fetch closes a few footguns: link-local and cloud-metadata-service IPs are blocked, DNS-rebind TOCTOU is plugged with a re-resolve at fetch time, and large bodies are capped (20 MB for spreadsheets).

## [5.10.0] - 2026-05-29

### Create a transaction straight from email HTML

When you have an invoice or bill as an email body (or any raw HTML) rather than a file, the agent can now create the draft transaction directly from that HTML. It is rendered and extracted in one step, with no need to save it to a file first. `create_bt_from_attachment` gains an `html` input, and `clio magic create` gains a `--html` flag (an inline string, or `@path` to read from a file). Uploading a file or pointing at a URL works exactly as before.

## [5.9.0] - 2026-05-29

Reconciliation — the workflow most often handed to an agent to finish — can now match a bank statement line to an **existing** open bill, invoice, or payment, instead of only creating a new one.

### Match a bank line to an existing open bill or invoice

Ask the agent to "reconcile this bank entry against bill X" and it records the payment against the open bill and reconciles the line in one step — no need to mark the bill paid first. Three new actions: match to existing bills/invoices/payments, bulk-accept suggested matches, and accept a learned-match suggestion. Foreign-currency entries are handled automatically — the exchange rate is resolved for you, so a USD bill paid from a USD account reconciles without entering a rate.

### Smarter auto-reconciliation suggestions

Auto-reconciliation suggestions now come back ready to act on: each one names the action to take and carries a confidence level, so the agent can clear high-confidence matches end-to-end and surface only the ones that need a human look. Matching an existing transaction is now the default — creating a duplicate is the fallback only when nothing matches.

## [5.8.1] - 2026-05-28

### Fixed

Pagination guidance for agents is now consistent everywhere. Search and list `offset` is a 0-indexed page number (offset 1 = the second page of `limit` rows), not a row-skip count. The MCP server instructions, the API skill rules, and the agent operating-rules file now all state this clearly, matching the CLI reference docs that already did. Six CLI `--offset` help texts that still read a bare "Offset" now read "Page number offset (0-indexed)" like the rest. No behavior change: the underlying pagination has always worked this way.

## [5.8.0] - 2026-05-28

Sprint 2 wave-2 ship. Daemon-side instrumentation + Anthropic prompt-cache pre-warm.

### Faster first response after the daemon starts

When `clio serve` boots with `LLM_PROVIDER=anthropic`, the daemon now seeds the Anthropic prompt cache during startup so the first real message after a daemon boot reads from cache instead of paying the cache-write cost. First-message time to first token drops by roughly one to two seconds. Opt out with `CLIO_DISABLE_PREWARM=1`. The pre-warm is fire-and-forget so daemon startup is not blocked.

OpenAI deployments skip the pre-warm automatically (different cache-pricing model). An equivalent prewarm for OpenAI Responses API context caching is on the follow-up list.

### Instrumentation for stack operators

Three new Prometheus metric families on the daemon `/metrics` endpoint:

- `clio_workflow_ttfmo_seconds{workflow, channel}`: time to first content event per workflow class. Workflow labels derive from the rubric corpus so the label space grows with the agent surface, not a hard-coded list. Tool-first turns count tool_start as the first event; see help text for the exact semantics.
- `clio_agent_repair_loops_total{channel, anchor_tool}`: count of sessions where the agent followed a repair suggestion and the original tool errored again. Informational only at this stage (no CI gate) until validated against a real-traffic labeled corpus.
- `clio_agent_repair_loop_size{channel}`: distribution of consecutive failed retries within a repair loop.

Each completed session also emits a `_event: session.complete` structured log line that rolls up turns, tool calls, repair loops, cost, workflow class, and cache hit ratio. Per-turn `agent.turn` log lines now also carry `isRepair: boolean` on each tool call so downstream consumers can trace the repair-loop pattern at turn resolution.

### Notes

No breaking changes. Tool count unchanged at 285. Default behavior preserved across every channel. Every new capability is opt-in via env var or surfaced only when the daemon is configured with a matching provider.

## [5.7.2] - 2026-05-28

Internal release — server-side daemon fixes. No user-facing changes since v5.7.1.

## [5.7.1] - 2026-05-28

Patch on top of v5.7.0.

### Fixed

- v5.7.0 release notes rewritten to remove em dashes (tone-profile alignment for the GitHub release notes pane).
- `jaz-agent-rules.md` template now states the current 285-tool count. Previous releases left it stale at 284, so fresh `practice` workspaces installed a contradictory rule file. The platform-rules template now syncs at release time alongside README + manifest.

### Internal

- `scripts/sync-stats.sh` extended to cover `src/templates/platform-rules/jaz-agent-rules.md`. Future tool-count drift on this path gets caught at validate-plugin time.

## [5.7.0] - 2026-05-28

Agent stack speed and delight pass. Wave 1 of the speed/delight masterplan ships as one release.

### Agent error recovery

When a tool call fails with a known-recoverable cause (resource not found, missing foreign key, duplicate reference, tax-direction mismatch), the response now carries a structured `repair` block telling the agent exactly which read-only tool to call next instead of leaving it to guess from free-text. The block always points at a `search_*`, `list_*`, `get_*`, `view_*`, or `describe_*` tool. Never a write or destructive one. Agents that decode the block recover in one turn instead of the usual three or four. The Telegram and ChatKit operator views surface the same suggestion as a "Suggested next step" line below the error.

### Pre-flight guard on finalize

Finalizing an invoice, bill, customer credit note, or supplier credit note without `accountResourceId` on every line item now fails fast with the same structured `repair` pointer (suggested next tool: `search_accounts`) without burning a round trip on the API. Applies to `create_*` calls with `saveAsDraft: false` and to all four `finalize_*` calls. Drafts still allow missing line item account IDs as before.

### Write tools can return the full entity

`create_invoice`, `create_bill`, `create_journal`, `create_contact`, and `create_item` now accept `returnFullEntity: true`. The agent gets the populated entity back from the create call instead of the previous `{ resourceId }` stub, so the standard "create then re-fetch" round trip collapses to one turn. Default behavior is unchanged.

### MCP flat mode with parallel-safe annotations

Hosts that benefit from a full eager tool list (Claude Code in particular) can opt into `JAZ_MCP_FLAT=1` to receive every tool with per-tool `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint` annotations on `tools/list`. With the hints in hand, the host parallelizes read-only chains roughly 2x. Default mode is unchanged (3-meta-tool lazy discovery at ~363 tokens) for hosts that prefer the smaller handshake.

### Operator-visible run metrics

Set `CLIO_CLI_METRICS=1` to print a one-line summary at the end of every invocation: turns, input/output/cached tokens, cost, wall-clock duration, and time-to-first-token where streaming applies. The same line appears in MCP stdio mode so hosts that surface stderr in tool-call panels can show it. Coexists with the existing daemon Prometheus metrics; they serve different audiences and both stay on. Off by default.

### Instrumentation for stack operators

New Prometheus histograms for time-to-first-token (`clio_llm_ttft_seconds`) and prompt cache hit ratio (`clio_llm_cache_hit_ratio`). New per-turn structured log line (`_event: "agent.turn"`) makes multi-turn cost and repair-loop patterns analyzable. PII redaction in the daemon logger now covers contact name, email, phone, and line-item description fields at three nesting depths.

### Notes

All changes hold the existing tool count (285) and overall manifest token cost. No breaking changes. Internal-only telemetry and ops tooling that supports this work is documented separately and is not part of the public extension surface.

## [5.6.10] - 2026-05-28

Internal release. Pre-release audit now also runs at commit time, in addition to the existing release-time check. No user-facing changes since v5.6.9.

## [5.6.9] - 2026-05-28

Internal release. Email channel daemon now sends the correct delegated-auth headers when calling the upstream API on behalf of an organization user (previously sent unrecognized header names, causing the upstream to reject every request with 401). No user-facing changes since v5.6.8.

## [5.6.8] - 2026-05-28

Internal release. Email channel deploy workflow now applies the Service manifest alongside the Deployment (previously only the Deployment was applied, leaving cluster DNS without a record of the Service on first-time deploys). No user-facing changes since v5.6.7.

## [5.6.7] - 2026-05-28

### Fixed — capsuleRecipe silent-null on trigger mutations (smoke tests 65 + 66)

When a trigger mutation (create_invoice / create_bill / create_journal / create_cash_in / create_cash_out) carries an inline `capsuleRecipe` payload that the post-commit publish can't accept, the API returns 201 with no `capsuleRecipeJob` field and no error reason on the body. The smoke suite's tests 65 + 66 hit this from v5.5.0 onwards and quietly failed for 20+ hours — three causes were tangled in: hardcoded `SGD` currency against a USD test org, attaching SALE-only DEFERRED_REVENUE to a journal, and using an Expense account in a Liability slot. None of these were visible on the response.

- Smoke test now derives the recipe currency from the org's account currencies (no more hardcoded SGD against USD orgs), uses ACCRUAL_REVERSAL (JOURNAL_MANUAL-compatible) for the journal-path capsuleRecipe test, and auto-creates an Accrued Liability account where needed. The soft 422 fallback on the journal happy-path test (which masked the silent-null bug) has been removed — it now hard-asserts a non-null `jobResourceId`. All 8 inline FAIL paths in sections 65 + 66 now feed `record_fire_failure()` so fire-test issues carry actual per-failure detail instead of `FAILURES_JSON: []`.
- New jaz-api Rule 156 codifies the single-currency v1 recipe constraint (recipe currency + every input account currency + base trx currency must all match — preview returns `ERR_RECIPE_ACCOUNT_CURRENCY_MISMATCH`, trigger silently nulls).
- New jaz-api Rule 157 codifies the `x-accountClass` slot constraint on every `*AccountResourceId` input field, with the exact JSON path (`data.versions[0].inputSchema`, not the top-level field which is null).
- Rule 143 (silent-null failure mode) expanded: lists all three known causes, gives the canonical diagnosis sequence (`preview_capsule_recipe` first, then `search_background_jobs` by `baseTransactionResourceId`), and documents the pre-flight gate.
- Rule 150 corrected: trigger mutations do NOT return 422 on a base-type mismatch — only `preview_capsule_recipe` does. The trigger silently nulls.
- All 10 capsuleRecipe-bearing tool descriptions now call out which base trx type each mutation accepts + the silent-null trap + `preview_capsule_recipe` as the pre-flight gate. `transaction-recipes` skill carries a three-gate pre-flight checklist + diagnosis flow.

### Internal

- `+216 tok` param-description surface (Rule 143 callout on shared `CAPSULE_RECIPE_PARAM`), `+52 tok` tool-description surface (per-mutation base-type guidance). Token budgets bumped accordingly with rationale. Net spend prevents the exact regression that just cost 20+ hours of fire-test failures.

## [5.6.6] - 2026-05-27

Internal release. Fixes two independent bugs blocking the cloud email channel from coming up: the daemon's readiness check was probing a URL that didn't exist (always returned 503), and the production startup validator was treating channel-specific env vars as fatal on a deployment that doesn't use them. No user-facing changes since v5.6.5.

## [5.6.5] - 2026-05-27

Internal release. Rewrote the v5.6.3 changelog entry to match the team's audience-facing template. No user-facing changes since v5.6.4.

## [5.6.4] - 2026-05-27

Internal release. Fire-test callback now reports honest pass/fail counts when smoke crashes mid-run instead of defaulting to "0/0" — fixes the deceptive `❌ fire tests failed (0/0)` Slack render that filed empty-detail issues on trigger repos.

- `.github/workflows/fire.yml` now log-scrapes per-test PASS/FAIL/SKIP markers when `RESULTS_JSON:` and `Results:` summary lines are both absent (smoke crash signature). On the crashed fire-output from run 26508315685, the new fallback recovers `944/1/6` (pass/fail/skip) where the old logic reported `0/0/0`.
- New callback fields `crashed: bool` and `last_section: string` flow through to Sentinel so the Slack render can distinguish "crashed mid-run at section X" from a real test-failure regression. Backwards-compatible — old Sentinel ignores unknown fields.

No user-facing changes since v5.6.3.

## [5.6.3] - 2026-05-27

Internal release. CI smoke-test harness reliability fixes. No user-facing changes since v5.6.2.

## [5.6.2] - 2026-05-27

Internal release. Cloud email channel deploy pipeline now runs end-to-end on the deploy host: build, image import, and cluster updates all happen over a single SSH session. Matches the deploy pattern already used by the other cloud channels. No user-facing changes since v5.6.1.

## [5.6.1] - 2026-05-27

Internal release. Cloud email channel deploy workflow now reads the kubeconfig from the team-standard secret name, matching the convention used by every other deploy in this org. No user-facing changes since v5.6.0.

## [5.6.0] - 2026-05-27

### Added — live pseudo-SQL schema discovery

- New `get_pseudo_sql_schema` tool returns the live curated catalog (70+ tables, 91+ join edges, 47+ allowlisted functions) AND the downloadable canonical agent skills doc (`jaz-pseudo-sql.md`, ~30 KB Agent Skills standard) in one call. Drop the `.md` body into your context as the syntax guide; treat the `tables[] / joins[] / functions[]` arrays as the column-list source. Call this BEFORE writing any pseudo-SQL query.
- Response carries a stable 16-char hex `version` field — cache by it within a session, refresh only on mismatch.
- New jaz-api Rule 155 lays down the call-first / version-cache-key contract.

### Changed

- `jaz-pseudo-sql` skill body now points at `get_pseudo_sql_schema` as the canonical schema source. The frontmatter Tools list, "Source of truth" section, and tool-selection section all reference the new tool.
- Pseudo-SQL has been split into its own `pseudo_sql` namespace (was bundled under `operational_reports`). Cleaner search-routing signal for ad-hoc-SQL intents.

### Removed

- The static `references/curated-schema.md` snapshot inside the `jaz-pseudo-sql` skill. It was a hand-derived 6-table probe that drifted instantly against the real 70-table catalog. The new tool replaces it with live data.

### Internal

- New `clio mcp-call <tool> [--args '<json>']` CLI command for invoking MCP tools directly from the CLI. Used by smoke + debug workflows when an MCP tool has no `clio` shadow (read-only tools like `get_pseudo_sql_schema`, `list_capsule_recipes`, etc.). Always emits JSON on stdout. Not an agent surface; zero token-budget impact.
- All pseudo-SQL + capsule-recipe smoke sections (61-66) now invoke MCP tools via `clio mcp-call` instead of raw HTTP — matches the rest of the smoke suite's `$CLIO ...` pattern and eliminates the API base-URL env var contract that drifted across the v5.5.0 → v5.5.1 releases.
- Smoke section 67 exercises `get_pseudo_sql_schema` end-to-end against the demo org (catalog floors + version stability + agentSkillsDoc structural marker).

## [5.5.3] - 2026-05-27

Internal release. Cloud email channel deployment-manifest fix: the reply-callback target was pointing at a non-existent in-cluster DNS name + wrong port. No user-facing changes since v5.5.2.

## [5.5.2] - 2026-05-27

Internal release. Email-channel infrastructure prep: tightened secret handling on the inbound auth path, restored a wire-format detail for downstream tooling, and added deploy-time guards against missing configuration. No user-facing changes since v5.5.1.

## [5.5.1] - 2026-05-27

Internal release automation update. No user-facing changes since v5.5.0.

Fixes the post-deploy fire-test smoke suite (sections 61–63, pseudo-SQL preview / validation / export probes) which was crashing on every fire run since v5.5.0 because the API base-URL env var was referenced unset and tripped `set -u`. Added a default so the smoke script can run end-to-end against the public Jaz API without extra env wiring.

## [5.5.0] - 2026-05-27

The Jaz public REST surface added IFRS capsule recipes + pseudo-SQL since v5.4.x. v5.5.0 wraps both end-to-end across the agent stack — 9 new tools, 10 existing trigger mutations gain optional recipe-trigger payload, two new skill docs, 13 new agent rules, plus subscriptions proration expansion.

### Added — IFRS capsule recipes (server-side recipe lifecycle)

The 5 IFRS capsule recipes (Prepaid Amortization, Loan Amortization, Accrual Reversal, Deferred Revenue, IFRS 16 Lease) now have a server-side path alongside the existing offline calculator (`plan_recipe` / `execute_recipe`). The new path creates real capsule entities + scheduler atoms via a single API call — useful when you want the capsule entity to show up in FE / reporting alongside the base transaction.

- **5 new tools** under `capsules_and_recipes` namespace, new `capsule_recipes` group:
  - `list_capsule_recipes` — list registered IFRS recipes + per-version JSON Schemas (source of truth for `recipeName`).
  - `get_capsule_recipe` — descriptor by enum name (PREPAID_AMORTIZATION, LOAN_AMORTIZATION, ACCRUAL_REVERSAL, DEFERRED_REVENUE, IFRS16_LEASE) with `versions[].inputSchema`.
  - `preview_capsule_recipe` — compute the blueprint without persisting; returns `{legs[], expectedOutput[], previewMarkdown}`.
  - `resume_capsule_recipe` — retry a FAILED recipe job from its failed leg. NOT idempotent (≤3 same-leg attempts then terminal `BLOCKED_AFTER_3_RESUME_ATTEMPTS`).
  - `rollback_capsule_recipe` — delete every scheduler atom posted by the recipe. `dryRun=true` previews safely (idempotent on already-rolled-back capsules).
- **10 trigger mutations gain optional `capsuleRecipe` payload** so you can create-and-fire in one shot:
  - `create_invoice`, `update_invoice` (DEFERRED_REVENUE)
  - `create_bill`, `update_bill` (PREPAID_AMORTIZATION)
  - `create_journal`, `update_journal` (DEFERRED_REVENUE, ACCRUAL_REVERSAL, IFRS16_LEASE)
  - `create_cash_in`, `update_cash_in` (LOAN_AMORTIZATION — cash-in = loan disbursement, canonical trigger)
  - `create_cash_out`, `update_cash_out` (loan repayment patterns)

  Mutually exclusive with `capsuleResourceId`. Response carries `capsuleRecipeJob: { jobResourceId, capsuleResourceId, recipeKey, idempotentHit, ... }` for polling and rollback.
- **`jaz-recipes` skill** gains a "Server-side recipe execution" section explaining offline-vs-server-side path selection, recovery flow (3-attempt resume → rollback), and the `fx-reval` double-post warning.
- **`plan_recipe` and `execute_recipe` descriptions** now point at the server-side path for the 5 overlap recipes so agents see both options out-of-the-box.

### Added — Pseudo-SQL ad-hoc reporting

The new pseudo-SQL DSL lets agents answer ad-hoc data questions that aren't covered by canonical `download_export` reports — top customers by revenue, FX-exposed bills, custom groupings, etc.

- **4 new tools** under `operational_reports` namespace, new `pseudo_sql` group:
  - `preview_pseudo_sql` — sync SELECT preview, up to 100 typed rows.
  - `export_pseudo_sql` — async CSV export kickoff; supports `Idempotency-Key` for dedup.
  - `get_pseudo_sql_export` — poll status; COMPLETED returns a short-lived (~15min) S3 download URL.
  - `run_pseudo_sql_and_download` — one-shot composite: kickoff + poll + fetch. Auto-`Idempotency-Key` from `sha256(query).slice(0,16)`. 25s default timeout (safe under typical MCP provider 30s ceiling). Returns CSV buffer by default; opt-in `downloadToFile=true` writes to `~/Downloads/`.
- **New `jaz-pseudo-sql` skill** with three reference docs: curated table inventory, 10+ query patterns by user intent, full error catalog with recovery paths.
- **`download_export`** description now cross-references pseudo-SQL for ad-hoc custom queries.

### Added — Subscription proration controls

- **`create_subscription` and `update_subscription` accept the full `proratedConfig` payload.** Customize the first prorated period via 4 new fields: `proratedStartDate`, `proratedAdjustmentLineText`, `itemResourceId` (non-inventory item for the adjustment line), and `includeNextPeriod` (bundles next full period at 2x quantity AND advances nextScheduleDate). Response now includes `bundledPeriodEndDate` + `bundledAmount` when `includeNextPeriod=true` — needed by downstream CN refund calculations.

### Added — 13 new agent rules

The `jaz-api` skill gains Rules 142-154 covering: capsuleRecipe payload semantics (mutual exclusion with capsuleResourceId, response shape, recovery path), RecipeName closed enum at the API layer, pseudo-SQL `truncated` / downloadUrl 15min expiry / cashflow IAS 7 template gate, resume terminal states + rollback-only fallback, partial-rollback retry safety, RECIPE_INVALID_BASE_TRANSACTION_TYPE, saveAsDraft + capsuleRecipe stash-then-fire on activation, Idempotency-Key server-side dedup primary, and rollback-on-non-recipe-capsule (422 RECIPE_ROLLBACK_JOB_NOT_FOUND — use `delete_capsule` for legacy capsules).

### Changed

- **`download_export(exportType='cashflow')`** description now flags the IAS 7 template requirement (404 `template_not_found` if no template configured).
- **`create_capsule` description** routes IFRS-recipe-driven flows to `preview_capsule_recipe` + `capsuleRecipe` payload; legacy manually-grouped capsules stay on `create_capsule`.
- **`list_capsule_types` description** disambiguates from `list_capsule_recipes` (different surfaces — types are PREPAID_EXPENSE et al; recipes are LOAN_AMORTIZATION et al with JSON Schema input contracts).
- **Tool count: 275 → 284.**

## [5.4.41] - 2026-05-23

Internal release. Fire-test callback now retries on transient Sentinel cold-start. No user-facing changes since v5.4.40.

## [5.4.40] - 2026-05-23

Internal release. `run_parallel` hardened against subshell exit-code-capture races. No user-facing changes since v5.4.39.

## [5.4.39] - 2026-05-23

Internal release. Fire-test workflow exit-code propagation hardened. No user-facing changes since v5.4.38.

## [5.4.37] - 2026-05-16

### Fixed
- **`view_auto_reconciliation` now accepts `MAGIC_RECONCILE_WITH_CASH_IN_OUT`** alongside the existing 4 recommendation types. This is the workflow type the Learned-Predictions (LP) engine emits, so agents can finally read LP-generated reconciliation suggestions for a bank account via the auto-recon tool. Previously, passing this value returned 500 because the enum on the tool didn't list it.

## [5.4.36] - 2026-05-16

Consolidated release notes for the v5.4.7 → v5.4.35 wave so what's new lands in one place. 19 patch releases shipped overnight on token-economics + skill-doc accuracy work; this entry collects the user-facing impact.

### Fixed
- **22 stale step-number cross-references** between recipe playbooks and engagement playbooks. The `quarterly-gst.md step Q` placeholder is gone; off-by-N citations are corrected (`monthly-close.md step 9` → `step 5` for depreciation; `step 8` → `step 7` for deferred-revenue / capital-WIP / intercompany capsule unwinding; `step 10` → `step 4` for employee leave accrual); current/non-current loan + lease reclassification is now correctly routed to `year-end-close.md Y6` instead of `annual-statutory.md step 8`. Agents following the practice → recipe → back-to-engagement loop now land on the right section every time.
- **4 invented API references** in skill examples. `capsule.customFields` (not a Capsule field — capsule-level context belongs in `title` / `description`; per-event narrative belongs in journal `tags` + `internalNotes`) and `JOURNAL_TYPE: 'DEPRECIATION'` (not a valid journal-type value — depreciation journals filter by `capsuleResourceId` or `tag: 'depreciation'`). Agents following year-end FA reconciliation, capital-WIP setup, or bank-loan playbooks no longer hit invalid filter or payload errors.

### Changed
- **Tool description efficiency.** Trimmed redundant prose from the 9 `bulk_upsert_*` tool descriptions and ~20 search tools (`search_invoices`, `search_journals`, `search_accounts`, etc.). Wire-shape contracts (FLAT vs nested-lineItems shape, NATURAL KEY warnings, sibling-tool pointers, pre/post-condition guards, error-code names) preserved verbatim — agents save ~254 tokens of schema overhead per turn for the same functionality.

## [5.4.7] - 2026-05-15

Internal release. Added 35 discovery test cases locking in agent-query → tool resolution across 19 canonical natural-language prompts ("close the books", "bank reconciliation", "WHT codes", etc.) plus cross-provider parity simulation (Anthropic full-list, OpenAI namespace-search). No user-facing changes since v5.4.6.

## [5.4.6] - 2026-05-15

### Changed
- **Recipe + job documentation rewritten end-to-end** for Jaz-native depth. Every recipe now names the canonical engine entry point (`plan_recipe(name: '...')`), the future-dated DRAFT journals it pre-emits, the practitioner monthly action (`bulk_finalize_drafts`), the dependency-resolution flow, and the error-recovery table. Every job now names MCP tool calls (e.g. `search_invoices`, `quick_reconcile`, `bulk_finalize_drafts`) instead of HTTP routes.
- **FX revaluation recipe is now verification-only.** Jaz auto-handles all period-end IAS 21.23 FX translation for foreign-currency monetary balances (AR, AP, cash, bank, intercompany, term deposits, FX provisions). Running `execute_recipe(name: 'fx-reval', ...)` would double-post; the recipe is repositioned as an independent cross-check via `clio calc fx-reval`.
- **Capsules deep-dive** added to building-blocks with 9 advanced multi-step transaction patterns (M&A lifecycle, restructuring, insurance claims, intercompany, CWIP-to-FA, etc.).
- **Audit-prep step expanded** with proactive audit-analyses pre-empt step (`download_export(exportType: 'analysis-anomalous-bills' | 'analysis-gl-journal-audit' | ...)`) so the practitioner runs the same audit-flag exports the auditor would, before handing over the pack.

### Removed
- **Outdated SG GIRO bank-file generators (DBS / OCBC / UOB)** removed from CLI and source. The CLI command `clio jobs payment-run bank-file` and its three format generators were unmaintained; bank-file generation now happens outside Jaz (via the bank's portal). Affects the CLI surface only — no API or MCP tool change.

## [5.4.5] - 2026-05-15

Internal docs release. The public README and AGENTS.md were rewritten for clarity. No user-facing extension changes since v5.4.4.

## [5.4.4] - 2026-05-15

### Changed
- Bank reconciliation suggestions are now clearly distinguished from execution. The `view_auto_reconciliation` tool is labelled READ-ONLY in its description, and agents are pointed at `quick_reconcile`, `apply_bank_rule`, or the per-entry `reconcile_*` tools when they want to actually post a reconciliation.
- Discoverability improved for "AR aging" / "dunning" / "recurring invoices" (lands on invoices), "CSV import" / "bulk upload" / "customer segmentation" (lands on contacts), and "payment run" / "batch payment" / "payment matching" (lands on payments).
- jaz-api skill description updated from "117 production gotchas" to "141 production gotchas" to match the actual rule count.

## [5.4.3] - 2026-05-12

Internal smoke-test fixture fix. No user-facing changes since v5.4.2.

## [5.4.2] - 2026-05-12

### Fixed
- **`bulk_upsert_chart_of_accounts` now works end-to-end.** The tool was returning an API validation error ("accounts is a required field") on every call since it shipped — affecting both the MCP tool and the companion `clio accounts bulk-upsert` CLI command. Existing chart-of-accounts entries were unaffected; only the bulk-upsert path was blocked. Single-account `create_account` calls were never impacted.

## [5.4.1] - 2026-05-10

Consolidated release notes for the v5.2.5 → v5.4.0 wave so what's new lands in one place. No code changes from v5.4.0.

### Added
- **New tool `get_contact_signals`** — read-only contact pattern lookup. Pull the cadence, outliers, divergences, currency / payment-terms / top-account / top-item modal patterns, and outstanding balance for any one contact (scoped to a transaction type: SALE, PURCHASE, SALE_CREDIT_NOTE, PURCHASE_CREDIT_NOTE). Use it to ask "what does this supplier normally look like?" before drafting a transaction. For draft-vs-history scoring after drafting, use `validate_drafts`.
- **New tool `bulk_upsert_chart_of_accounts`** — bulk create or update up to 500 chart-of-accounts entries in a single sync call. Returns `resourceIds` for successful rows alongside `failedRows` (with row index, column name, value, error code, and message) and `failedCount` for partial-success introspection. Dedup is by NAME, not code — duplicate-name rows surface `ORGANIZATION_CHART_OF_ACCOUNT_DUPLICATED` per row while other rows in the same batch still succeed. Companion CLI: `clio accounts bulk-upsert --input <file.json>`.
- **9 IFRS 18 chart-of-accounts classification types** (effective 2027) added alongside the classic 12: Discontinued Expense, Discontinued Income, Finance Cost, Financing Income, Goodwill, Income Tax Expense, Investing Expense, Investing Income, Investment. Unambiguous variants are normalized client-side ("income tax" → Income Tax Expense, "investments" → Investment, "finance costs" → Finance Cost). "Interest expense" / "interest income" are intentionally NOT auto-classified — under IFRS 18, those can land in either Financing or Investing depending on the entity's business activity, so the agent must pick the explicit canonical string. Classic types still work — IFRS 18 is purely additive.

### Changed
- **`validate_drafts` now returns rich per-result enrichment** — every entry in the response carries `contactSignals` (Mid-7 contact-history insight: cadence, outliers, severity, divergences, outstanding balance — populated against the draft's contact) and `breakdown` (Balance-panel payload: line items + transaction-level metadata like subtotal, tax, total, paymentRecorded, balance, exchangeRate). Top-level `contactSignalsMeta.unavailable=true` signals the freshness layer was offline for the whole batch. The tool description cross-references `get_contact_signals` for stand-alone history lookups without a draft.
- **`bulk_upsert_currency_rates` surfaces per-row failures** — response now includes `failedRows[]` (with row index, column name, value, error code, message) and `failedCount` alongside successful `resourceIds`. Agents can introspect partial-failure detail without polling a background job. Also documented `rateApplicableTo` defaulting: omitting it now means the API defaults to `rateApplicableFrom - 0.999ms`, preventing temporal gaps in rate lookups.
- **`bulk_upsert_contacts` documents the 5 request-level validation rules** that fail the whole batch with HTTP 422: `customer` or `supplier` must be true per row (the API backfills omitted flags from the existing contact on update), `emailList` entries must be unique within a contact (case-insensitive), payment-terms `value` must be a positive integer when `name` != "CUSTOM", contact `name` must be unique within the batch, and `addressLine1` is required when a `billingAddress` / `shippingAddress` object is provided. Pre-validate client-side: one bad row drops the whole batch.

## [5.4.0] - 2026-05-10

### Added
- New tool `bulk_upsert_chart_of_accounts` — bulk create/update up to 500 chart-of-accounts entries in a single sync call (no jobId polling). Returns `resourceIds[]` for successful rows alongside `failedRows[]` (with `rowIndex`, `columnName`, `columnValue`, `errorCode`, `errorMessage`) and `failedCount` for partial-success introspection. Common per-row error: `ORGANIZATION_CHART_OF_ACCOUNT_DUPLICATED` when a row's name collides with an existing account (dedup is by NAME, not code) — other rows in the batch still succeed. Accepts the classic 12 + 9 IFRS 18 `accountType` values; common variants normalized client-side. Companion CLI `clio accounts bulk-upsert --input <file.json>` for human-driven imports.

## [5.3.2] - 2026-05-10

### Added
- Chart of accounts now accepts the 9 IFRS 18 classification types (effective 2027) alongside the classic 12: **Discontinued Expense**, **Discontinued Income**, **Finance Cost**, **Financing Income**, **Goodwill**, **Income Tax Expense**, **Investing Expense**, **Investing Income**, **Investment**. The `create_account` tool description enumerates them; `normalizeAccountType` maps unambiguous variants client-side ("income tax" → Income Tax Expense, "investments" → Investment, "finance costs" → Finance Cost). Ambiguous "interest expense" / "interest income" are intentionally NOT auto-mapped (under IFRS 18, those can land in either Financing or Investing depending on the entity's business activity — agents must pick the explicit canonical string). Classic types still work — IFRS 18 is purely additive.

## [5.3.1] - 2026-05-10

### Changed
- `validate_drafts` per-result responses now carry `contactSignals` (Mid-7 contact-history insight: cadence, outliers, severity, divergences, outstanding balance — populated against the draft's contact) and `breakdown` (Balance-panel payload: line items + trx-level metadata like subtotal, tax, total, paymentRecorded, balance, exchangeRate). Top-level `contactSignalsMeta.unavailable=true` signals the freshness layer was offline for the whole batch. The tool description cross-references `get_contact_signals` for stand-alone history lookups without a draft.

## [5.3.0] - 2026-05-10

### Added
- New tool `get_contact_signals` — read-only pattern intelligence for any contact (cadence, outliers, currency / payment-terms / top-COA / top-item modal patterns, outstanding-balance snapshot, severity bucket). Scope to one business-transaction type via the required `btType` param (SALE | PURCHASE | SALE_CREDIT_NOTE | PURCHASE_CREDIT_NOTE). Use this for stand-alone "what does this contact normally look like?" lookups before drafting a transaction. For draft-vs-history scoring after drafting, keep using `validate_drafts`.

## [5.2.7] - 2026-05-10

### Changed
- `bulk_upsert_contacts` description now spells out the five request-level validation rules that fail the whole batch with HTTP 422: `customer` or `supplier` must be true per row (the API backfills omitted flags from the existing contact on update), `emailList` entries must be unique within a contact (case-insensitive), payment-terms `value` must be a positive integer when `name` != "CUSTOM", contact `name` must be unique within the batch, and `addressLine1` is required when a `billingAddress` / `shippingAddress` object is provided. Pre-validate client-side: one bad row drops the whole batch.

## [5.2.6] - 2026-05-10

### Changed
- `bulk_upsert_currency_rates` now surfaces per-row failures: response includes `failedRows[]` (with rowIndex, columnName, columnValue, errorCode, errorMessage) and `failedCount` alongside successful `resourceIds`. Agents can introspect partial-failure detail without polling a background job.
- Documented `rateApplicableTo` defaulting: omitting it now means the API defaults to `rateApplicableFrom - 0.999ms`, preventing temporal gaps in rate lookups.

## [5.2.5] - 2026-05-10

Internal release. No user-facing changes since v5.2.4.

## [5.2.4] - 2026-05-08

Internal release automation update. No user-facing changes since v5.2.3.

## [5.2.3] - 2026-05-06

### Changed
- Refreshed connector store copy. Tighter positioning: Jaz in your agents, full-featured accounting, finance, and reporting. IFRS-first, multi-currency, multi-user.

## [5.2.2] - 2026-05-05

### Fixed
- **Anomaly / audit / risk reports now actually generated, not just discoverable.** Asking the agent for "anomalous bills 2026" or "cashflow anomalies" was reaching the export tool (since 5.2.1) but the agent was picking the wrong export tool — `export_records`, which dumps raw bill rows — instead of `download_export`, which generates the analytical report. Tool descriptions now explicitly disambiguate so the right tool runs.

## [5.2.1] - 2026-05-05

### Fixed
- **Anomaly detection and audit reports now discoverable.** Asking the agent for "anomalous bills", "anomalous invoices", "cashflow anomalies", "GL journal audit", "exchange rate audit", "receivables customer risk", or "cash expense health" now reaches the data export tool that generates them. Same fix surfaces the IFRS recipe library (depreciation, IFRS 16 lease, ECL, FX revaluation, asset disposal, hire purchase, fixed deposit, amortization) when asking by calculation type instead of by name.
- **Exchange Rates Summary export (`analysis-exchange-rate-audit`) listed in download_export.** The export type was already supported by the API but missing from the agent-facing list of available exports.
- **Depreciation method names corrected.** Agent-facing copy now lists the actual supported methods (SL / DDB / 150DB), not the SYD method that was never implemented.

## [5.2.0] - 2026-05-05

### Added
- **Practitioner workspace.** Set up a structured client folder once, then run period work from inside it forever after. The agent reads each client's `CLIENT.md` (FY end, GST scheme, COA mapping, banks, recurring accruals, materiality threshold) before invoking any Jaz API tool, so it stays hyper-contextual to that specific client across sessions.

  Six new offline tools — `practice_init`, `practice_list_clients`, `practice_load_client`, `practice_onboard_client`, `practice_create_engagement`, `practice_load_engagement` — manage the workspace at `~/Documents/Jaz Practice/` (override with `PRACTICE_HOME` env or the `--root` flag). Same surface from the CLI: `clio practice <subcommand>`.

  Engagement types ship with concrete checklist templates that name the specific Jaz tools, recipes, and calculators each phase invokes:
  - **monthly-close** — drives `generate_month_end_blueprint` plus `plan_recipe` for accruals, depreciation, FX revaluation, prepaid recognition.
  - **quarterly-gst** — Singapore F5 boxes 1-16, output/input tax cross-check, IRAS-specific.
  - **annual-statutory** — year-end audit + corporate tax + ACRA + IRAS workstreams.
  - **onboarding** — new-client takeover from prior firm: opening balances, COA setup, multi-currency, first-month reconciliation. Triggers the `jaz-conversion` skill when migrating from Xero / QuickBooks / Sage / MYOB.

  Multi-org agencies: `CLIENT.md.jaz_api_key_override` overrides the firm default for that client only. Resolution chain: CLIENT override → PRACTICE default → `JAZ_API_KEY` env. Same key never serves two clients accidentally.

- **`jaz-practice` skill.** Sixth skill in the bundle. Routes practitioner intent ("close the books for Acme March") to the right engagement type and loads the canonical playbook from `references/<type>.md`. Cross-referenced from the existing skills (jaz-jobs, jaz-recipes, jaz-conversion, jaz-api) so the agent always knows where to go for deeper detail.

### Changed
- **Existing skills audited for cross-references.** Each of the 12 jaz-jobs blueprints and 16 jaz-recipes recipes now names the engagement type it typically appears in. The jaz-api skill TOC reorders practitioner-relevant content first, integrator-only content later. The jaz-cli skill labels itself as power-user / automation surface so practitioners on Claude Desktop don't load it unnecessarily.
- Tool count: 266 → 272 (six new `practice_*` tools).
- Command groups: 54 → 55 (new `clio practice`).

## [5.1.6] - 2026-05-01

### Added
- **Skill content as MCP resources.** Five Jaz skill domains (api, cli, conversion, jobs, transaction-recipes) and the full help center are now addressable via `jaz://skill/{domain}` and `jaz://help-center/{slug}` URIs. Agents can list and read them through standard MCP `resources/list` and `resources/read` calls. Pairs with `search_help_center`: search to triage, read for full content. No account needed.

## [5.1.5] - 2026-05-01

### Added
- **Help center search.** New `search_help_center` tool lets the agent answer "how do I..." and "what is..." questions about Jaz from inside Claude. Returns top matching articles with title, section, snippet, and source URL. Works without an account. Covers the full Jaz help center bundled with the connector.

## [5.1.4] - 2026-05-01

### Changed
- Refreshed install page copy to lead with what Jaz brings to your accounting workflow instead of permissions language.
- The "no API key" message now points to jaz.ai for getting a key, instead of pointing at command-line tools that prospects don't have. Calculators, blueprints, and help center search continue to work without an account.
- `plan_recipe` tool description now surfaces all the supported recipes (loans, IFRS 16 leases, depreciation, FX revaluation, ECL provisions, IAS 37 provisions, fixed deposits, asset disposals, accruals, leave, dividends, prepaids, deferred revenue) so an agent can discover them on day one without an account.

## [5.1.3] - 2026-05-01

### Fixed
- Startup crashes now log a stack trace to Claude Desktop's connector log before the connector exits, instead of disappearing as a silent "process exited early." Makes connection issues self-diagnosable from the log.

## [5.1.2] - 2026-05-01

### Fixed
- **MCP server no longer crashes on startup in Claude Desktop when no API key is configured.** Claude Desktop's manifest binding (`JAZ_API_KEY=${user_config.api_key}`) passes the literal unsubstituted `${user_config.api_key}` string when the user hasn't entered a key. The CLI's key parser rejected the literal and the action handler exited with code 1 — leaving Claude Desktop showing "Server disconnected." The connector now sanitizes substitution-failure values, treats empty/whitespace as unset, and degrades to offline mode on any auth-parse error instead of exiting. Offline tools (calculators, job blueprints) work; API tools return a friendly hint pointing the user at connector settings.

## [5.1.1] - 2026-05-01

### Breaking changes

- **Removed `clio search` command and `universal_search` MCP tool.** The Typesense-backed universal cross-entity search was frontend-typeahead infrastructure that leaked into the agent/CLI surface. For programmatic search, use the structured `--query` syntax on per-entity search commands:
  ```
  clio invoices search --query 'customer:acme AND status:unpaid AND $500+' --json
  clio bills search --query '$50+ AND date:-90d' --json
  clio contacts search --query 'customer:yes' --json
  ```
  The full DSL (AND/OR/NOT, parentheses, amount ranges, date ranges, wildcards, sort) is documented in the API skill's `references/search-syntax.md`.
- **Tool count: 266 → 265** (`universal_search` removed).

### Fixed
- Stale references to the removed `clio search` command cleaned up across the README.
- `clio drafts validate`, `clio drafts convert-to-active`, `clio drafts submit-for-approval` now register correctly (were returning "unknown command 'drafts'" since 4.58.0).
- `bulk_upsert_journals` schema docs corrected. Natural key is `journalReference` (not `reference`), legs field is `journalEntries[]` (not `entries[]`), each leg uses `debitAmount` + `creditAmount` (not `amount` + `type`).
- `bulk_upsert_fixed_assets` schema docs corrected. Request uses `valueDate` (the GET response uses `purchaseDate`); also documents `cost`/`purchaseAmount` and `effectiveLife`/`usefulLifeMonths` as accepted synonyms.
- `--all` mode no longer fetches every page before slicing. List and search commands now early-stop once `--max-rows` is reached, eliminating multi-minute hangs on busy datasets.

### Changed
- CLI default `--max-rows` lowered from 10,000 to 1,000 for `--all` mode across every list/search command. Pass `--max-rows N` explicitly to fetch more.
- Auth-gated tool error message clarifies that the API key can be set in connector settings (Claude Desktop) as well as via env var or CLI.

## [5.0.0] - 2026-05-01

### Breaking changes

- **Removed `clio search` command and `universal_search` MCP tool.** The Typesense-backed universal cross-entity search was frontend-typeahead infrastructure that leaked into the agent/CLI surface. For programmatic search, use the structured `--query` syntax on per-entity search commands:
  ```
  clio invoices search --query "customer:acme AND status:unpaid AND $500+" --json
  clio bills search --query "$50+ AND date:-90d" --json
  clio contacts search --query "customer:yes" --json
  ```
  The full DSL (AND/OR/NOT, parentheses, amount ranges, date ranges, wildcards, sort) is documented in the API skill's `references/search-syntax.md`.
- **Tool count: 266 → 265** (`universal_search` removed).
- **Internal API: `core/api/search.ts` and `universalSearch()` removed.** No longer importable.

### Added

- 6 new structured-query smoke tests in section 57 (k–p) exercising the full `--query` DSL: AND + amount ranges, OR + parens + AND, NOT + sort, amount lower-bound + date range, ref wildcard + status, 3-way OR + outer AND.

## [4.58.5] - 2026-04-30

### Fixed
- **`drafts` CLI was never wired** — `clio drafts validate`, `clio drafts convert-to-active`, `clio drafts submit-for-approval` returned "unknown command 'drafts'" since 4.58.0. Now registered in `src/index.ts`.
- **`bulk_upsert_journals` schema docs were wrong** — natural key field is `journalReference` (NOT `reference`), legs field is `journalEntries[]` (NOT `entries[]`), each leg uses `debitAmount`+`creditAmount` (NOT `amount`+`type`). Existing tool calls using the wrong field names were silently failing at the API worker. Tool registry, SKILL docs, and field-map reference all updated.
- **`bulk_upsert_fixed_assets` schema docs were wrong** — request uses `valueDate` (the GET response uses `purchaseDate`); also documents `cost`/`purchaseAmount` and `effectiveLife`/`usefulLifeMonths` as accepted synonyms. Sending `purchaseDate` returned a generic 400 "Invalid request body".
- **`paginatedFetch` no longer fans out unbounded fetches** — `--all` mode now early-stops once `--max-rows` is reached. Previously it pulled every page then sliced, causing minute-long hangs on busy sandboxes.

### Changed
- **CLI default `--max-rows` lowered from 10,000 → 1,000** for `--all` mode across every list/search command. Pass `--max-rows N` explicitly to fetch more. Combined with the early-stop fix above, prevents accidental multi-thousand-row fetches.
- **5 bulk-upsert tool descriptions tightened** with gotchas surfaced by integration testing — FLAT vs NESTED distinction for invoices/bills, journals naming, manual-journal auto-add-bank-leg warning, invoice-receipt / bill-receipt BSE-type requirement, fixed-asset date-field mismatch.
- **Skill docs extended** — `api/SKILL.md` gained rules 131-135 (complete-drafts before promote, manual-journal auto-add, BSE-type, FLAT vs NESTED, recon line-item naming). `cli/SKILL.md` + `references/agent-gotchas.md` + `references/command-catalog.md` now cover reconciliations + drafts namespaces and `bills draft list` attachment fan-out warning.

## [4.58.2] - 2026-04-29
- 247 → 266 tools across three new capability areas. Single user-facing release covering everything published since 4.55.6.
- Bulk-upsert (8 tools, async, max 500 rows/call):
  - `bulk_upsert_invoices`, `bulk_upsert_invoice_line_items`
  - `bulk_upsert_bills`, `bulk_upsert_bill_line_items`
  - `bulk_upsert_customer_credit_notes`, `bulk_upsert_supplier_credit_notes`
  - `bulk_upsert_journals` (debit + credit must balance per row)
  - `bulk_upsert_fixed_assets` (`registrationType`: NEW or TRANSFER)
- Reconciliations namespace (8 tools, commit a reconciliation against a bank statement entry):
  - Async: `quick_reconcile`, `apply_bank_rule`
  - Sync: `reconcile_direct_cash_entry`, `reconcile_cash_journal`, `reconcile_manual_journal`, `reconcile_cash_transfer`, `reconcile_invoice_receipt`, `reconcile_bill_receipt`
- Drafts lifecycle namespace (3 tools, one call accepts up to 500 items mixing any combination of invoices, bills, customer credit notes, supplier credit notes):
  - `validate_drafts` (sync, eligibility check)
  - `convert_drafts_to_active` (async)
  - `submit_drafts_for_approval` (async)
- Bulk-upsert dates are ISO 8601 (`YYYY-MM-DD`) only. The `dateFormat` field is gone.
- Drafts convert/submit and the 6 sync reconciliation endpoints are not idempotent. Filter drafts by `status: DRAFT` before submitting; confirm reconciled state before retrying a sync recon call.
- Includes the 4.58.1 release-pipeline hotfix.

## [4.58.1] - 2026-04-29
- Internal release-pipeline fix: scrubbed an internal codename from the 4.56.0 CHANGELOG entry that was tripping the public-mirror confidential audit and blocking npm publishes since 4.56.0. No code or behavior change.

## [4.58.0] - 2026-04-29
- Add 3 server-side draft lifecycle tools wrapping `/api/v1/drafts/*`. **Bulk-action friendly:** all three accept up to 500 items in ONE call, mixing any combination of invoices (`SALE`), bills (`PURCHASE`), customer credit notes (`SALE_CREDIT_NOTE`), and supplier credit notes (`PURCHASE_CREDIT_NOTE`). No per-entity tools needed — one call covers them all. Journals have their own approval flow.
  - `validate_drafts` + `clio drafts validate` — sync; per-item eligibility check, no state change. Safe to call repeatedly.
  - `convert_drafts_to_active` + `clio drafts convert-to-active` — async, returns a job ID.
  - `submit_drafts_for_approval` + `clio drafts submit-for-approval` — async, returns a job ID.
- Convert/submit are NOT idempotent — a second call on already-promoted drafts returns 422. Filter the draft list by `status: DRAFT` before submitting.
- Shared `assertDraftItems` validator builds on the existing `assertBatchArray` helper to reject malformed batches client-side (non-array, empty, >500, missing/empty `btResourceId`, invalid `btType`) with row-indexed error messages.

## [4.57.2] - 2026-04-29
- Internal refactor: 4 reconciliation tool executors (`quick_reconcile`, `apply_bank_rule`, `reconcile_cash_journal`, `reconcile_manual_journal`) now use the shared `assertBatchArray` helper for empty-array / max-cap checks, matching the pattern used by the 9 bulk-upsert tools. No user-facing behavior change.

## [4.57.1] - 2026-04-29
- Add client-side validation to `reconcile_invoice_receipt` and `reconcile_bill_receipt` — reject empty / >500 line items and non-ISO 8601 date fields (`valueDate`, `dueDate`, `recordedPayment.valueDate`) before submission. These two endpoints create AR/AP transactions and reconcile them in one non-idempotent call, so catching shape problems client-side prevents partial-write recovery.

## [4.57.0] - 2026-04-29
- New `reconciliations` namespace + 8 tools wrapping `/api/v1/reconciliations/*`. These commit a reconciliation decision against a bank statement entry — distinct from the existing `view_auto_reconciliation` (which queries suggestions only).
  - Async (returns a job ID — poll with `clio background-jobs get <jobId>`):
    - `quick_reconcile` + `clio recon quick-reconcile` — bulk-match bank entries to journals (max 500)
    - `apply_bank_rule` + `clio recon bank-rule` — apply a bank rule to a batch of entries (max 500)
  - Sync (returns the reconciled entry status):
    - `reconcile_direct_cash_entry` + `clio recon direct-cash-entry` — single-line cashflow journal; direction inferred from entry sign
    - `reconcile_cash_journal` + `clio recon cash-journal` — multi-line cashflow journal (max 200 lines)
    - `reconcile_manual_journal` + `clio recon manual-journal` — double-entry; bank-side leg auto-added by API
    - `reconcile_cash_transfer` + `clio recon cash-transfer` — inter-account transfer
    - `reconcile_invoice_receipt` + `clio recon invoice-receipt` — AR: creates an invoice and reconciles
    - `reconcile_bill_receipt` + `clio recon bill-receipt` — AP: creates a bill and reconciles
- Most fields prefill from the bank entry when omitted (`valueDate`, `dueDate`, payment amount, direction).
- Rule reminder: the 6 sync endpoints are NOT idempotent on the same `bankStatementEntryResourceId` — confirm reconciled state before retrying. Concurrent calls on the same entry race.

## [4.56.2] - 2026-04-29
- Internal refactor: extracted a shared `assertBatchArray()` helper for the 9 bulk-upsert tools (contacts, invoices, invoice line items, bills, bill line items, customer credit notes, supplier credit notes, journals, fixed assets). The empty-array / max-500 checks were duplicated in each executor; they now go through one validator. No user-facing behavior change.

## [4.56.1] - 2026-04-29
- Fix bulk-upsert tool descriptions to point users at `search_background_jobs` (with `resourceId` filter) for per-row PARTIAL_SUCCESS error details. Previous wording referenced a `get_background_job` tool that doesn't exist; the same response from `search_background_jobs` already carries `errorDetails`.
- Add client-side date validation for the 8 transaction bulk-upsert tools — invalid `valueDate` / `dueDate` / `depreciationStartDate` (anything outside `YYYY-MM-DD`) and any leftover `dateFormat` field now error out before submission with a row-indexed message, instead of failing async mid-job.

## [4.56.0] - 2026-04-29
- Add 8 transaction bulk-upsert tools — import or update large batches in one call (max 500 per call), all async (return a job ID — poll with `clio background-jobs get <jobId>`):
  - `bulk_upsert_invoices` + `clio invoices bulk-upsert` (natural key: `invoiceReference`)
  - `bulk_upsert_invoice_line_items` + `clio invoices bulk-upsert-line-items` (nested line items per invoice)
  - `bulk_upsert_bills` + `clio bills bulk-upsert` (natural key: `billReference`)
  - `bulk_upsert_bill_line_items` + `clio bills bulk-upsert-line-items` (nested line items per bill)
  - `bulk_upsert_customer_credit_notes` + `clio customer-credit-notes bulk-upsert`
  - `bulk_upsert_supplier_credit_notes` + `clio supplier-credit-notes bulk-upsert`
  - `bulk_upsert_journals` + `clio journals bulk-upsert` (multi-leg manual journals; debit + credit must balance)
  - `bulk_upsert_fixed_assets` + `clio fixed-assets bulk-upsert` (`registrationType` `NEW` or `TRANSFER` per row)
- Dates on bulk-upsert payloads are ISO 8601 (`YYYY-MM-DD`) only — the previously-tolerated `dateFormat` field has been removed API-side.
- 247 → 255 MCP tools

## [4.55.6] - 2026-04-12
- Internal release automation update. No user-facing changes since v4.55.5.

## [4.55.5] - 2026-04-10
- Multi-org MCP auth: comma-separated API keys (`jk-aaa,jk-bbb`) — one MCP server, multiple organizations
- New `list_organizations` meta-tool exposed in multi-org mode (4 meta-tools instead of 3)
- Optional `org_id` parameter on `execute_tool` for per-request org routing; ignored in single-org mode
- 5 new tools: `get_export_columns`, `preview_export_records`, `export_records`, `search_background_jobs`, `bulk_upsert_contacts`
- 247 MCP tools total (+5 from v4.53.0)
- Stability: 30s per-command timeout in smoke tests; dedup guards now verify exact match client-side; items bulk-upsert search uses `--filter`
- 58/58 MCP integration tests passing (28 no-auth + 21 auth + 9 multi-org)

## [4.54.0] - 2026-04-09
- Add export-records API + CLI (`clio export-records columns/preview/download`) + 3 MCP tools (`get_export_columns`, `preview_export_records`, `export_records`)
- Add background-jobs search API + CLI (`clio background-jobs search/get`) + MCP tool (`search_background_jobs`) — universal async job tracking layer
- Add contacts bulk-upsert API + CLI (`clio contacts bulk-upsert`) + MCP tool (`bulk_upsert_contacts`) — async (returns jobId), unlike items bulk-upsert (sync)
- 242 → 247 MCP tools; 51 → 53 CLI command groups; 2,718 → 2,748 unit tests

## [4.53.0] - 2026-03-10
- Multi-org auth: PAT (pat_...) and comma-separated API keys (jk-aaa,jk-bbb) in MCP server
- New `list_organizations` meta-tool for multi-org mode
- `org_id` parameter on `execute_tool` for per-request org routing
- `parseKeyInput()` with full edge case handling (mixed types, duplicates, invalid formats)
- Upgrade title generation model to gpt-5.4-nano-2026-03-17

## [4.23.0] - 2026-03-06
- Add custom fields, tags, and nano classifiers across CLI, MCP, and skills
- Patch hono and @hono/node-server security vulnerabilities
- Replace stale OAS with placeholder, fix sanitization regex
- Upgrade default OpenAI model to gpt-5.4-2026-03-05

## [4.22.1] - 2026-03-04
- Add missing CLI commands for all registered tools
- Fix auto-reconciliation endpoint URL to `/search-magic-reconciliation`

## [4.22.0] - 2026-03-04
- Expand tool registry from 146 to 200+ tools for full bookkeeper coverage
- Resolve 12 smoke test failures across CLI and infrastructure
- Add build step to release-to-mirror and validate-plugin workflows
- Replace confidential codename in field-map.md

## [4.21.2] - 2026-03-04
- Resolve 12 smoke test failures across CLI commands and infrastructure

## [4.21.1] - 2026-03-04
- Fix bank record search — broken date filter, missing filter params, wrong type
- Enforce same-contact constraint on N:1 bank match (Phase 3)
- Input validation, defensive guards, ESM-safe sync

## [4.21.0] - 2026-03-04
- Add `add_bank_records` tool — JSON POST for creating 1-100 bank records per call (`clio bank add-records`)
- Fix bank record search sort field: `date` → `valueDate`
- Update skill docs: bank record creation methods, error catalog, field map

## [4.20.1] - 2026-03-03
- Combined MCP config examples in README
- Removed duplicate API gotchas table (covered by skills)
- Updated README tagline and descriptions
- Added Clio trademark notice

## [4.20.0] - 2026-03-02
- Structured MCP error responses with status codes and actionable hints
- Input validation in MCP path (fail before hitting API)
- Destructive hint annotations for pay/finalize/refund/remove operations
- Org context display in MCP server instructions and stderr
- Search invoices/bills now match by contact name
- DRY tool architecture: shared errors + validation across MCP and daemon

## [4.19.0] - 2026-03-02
- DRY tool architecture — single source of truth for MCP, drafts, and jobs
- 145 tools from unified TOOL_DEFINITIONS

## [4.18.0] - 2026-03-02
- Auth onboarding on bare `clio` invocation
- Correct offset semantics for pagination

## [4.17.0] - 2026-02-28
- Resolved 19 smoke test failures
- Removed smoke-test from assets (confidential audit)
- Synced stale stats (test count, doc line counts)

## [4.16.0] - 2026-02-25
- Initial public release
- 145 agent tools, 13 financial calculators, 12 accounting jobs
- 4 agent skills (API, conversion, transaction recipes, jobs)
- MCP stdio server for Claude Code and AI tools
- CLI with 38 command groups
