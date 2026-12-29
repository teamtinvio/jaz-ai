# Clio

<p align="center">
  <a href="https://www.npmjs.com/package/jaz-clio"><img src="https://img.shields.io/npm/v/jaz-clio?style=for-the-badge&logo=npm" alt="npm"></a>
  <a href="https://www.npmjs.com/package/jaz-clio"><img src="https://img.shields.io/npm/dm/jaz-clio?style=for-the-badge&label=downloads" alt="npm downloads"></a>
  <img src="https://img.shields.io/badge/tools-572-blue?style=for-the-badge" alt="572 tools">
  <a href="https://github.com/teamtinvio/jaz-ai/blob/main/LICENSE"><img src="https://img.shields.io/github/license/teamtinvio/jaz-ai?style=for-the-badge&color=green" alt="License"></a>
</p>

<p align="center"><b>Fastest ledger for agents.</b><br>Jaz accounting on the command line, and inside any AI agent.</p>

572 tools · 84 command groups · 17 report types · 7 skills · 11 job playbooks · 154 field-tested API rules.

```bash
npm install -g jaz-clio
```

Node.js 18+. Works with [Jaz](https://jaz.ai) and [Juan Accounting](https://juan.ac) on the same API.

## Contents

- [Three ways in](#three-ways-in)
- [Auth](#auth)
- [CLI](#cli)
  - [Foreign currency](#foreign-currency)
- [MCP server](#mcp-server)
- [Skills](#skills)
- [Jaz Kit · run your practice](#jaz-kit--run-your-practice)
- [Help-center search](#help-center-search)
- [Privacy](#privacy) · [Support](#support) · [License](#license)

## Three ways in

| | What it is | Try it |
|---|---|---|
| **CLI** | Jaz accounting as commands | `clio invoices list` |
| **MCP** | A local server for Claude Code, Cursor, Codex, Copilot | `clio mcp` |
| **Skills** | Teach any agent the Jaz API, no server needed | `clio init` |

On top of these, one layer for accountants closing real books across many companies: **[Jaz Kit](#jaz-kit--run-your-practice)**.

## Auth

```bash
clio auth login           # sign in to Jaz in your browser (OAuth, the default)
clio auth whoami          # verify
```

The CLI and local MCP share the session and refresh its tokens automatically. Add `--no-browser` to open the printed link yourself on the same computer.

- **Pin an organization**: `clio auth organizations --json` lists the ones you can reach. Put `--org oauth:<resourceId>` on every organization-scoped command, or set a default with `clio auth select <resourceId>`.
- **Agents**: `clio auth login --json` sends the sign-in link to stderr and only the result and the organization choices to stdout.
- **API keys and personal access tokens** (optional): create a key in Jaz under **Settings > Access Management > API Keys**, save it with `clio auth add <key> --as <label>`, and use it with `--org <label>`. `JAZ_API_KEY` and `--api-key` also work.
- **Which one wins**: `--org` overrides an inherited `JAZ_API_KEY`; without `--org`, the environment key is used. Do not combine `--api-key` with `--org`.
- **Sign out**: `clio auth logout` removes the local session and keeps API-key profiles. Revoke the grant in Jaz to remove remote access.

Never commit saved credentials to a workspace.

## CLI

```bash
clio invoices create --contact "ACME" --date 2026-10-05 --due 2026-11-04 --auto-ref \
  --lines '[{"name":"Consulting","quantity":1,"unitPrice":500}]' --json   # draft an invoice
clio bank import --file statement.csv --account <id>    # import and auto-reconcile
clio exports download --type profit-and-loss --format PDF  # download the P&L as a PDF
clio loans preview-schedule --input loan.json         # a loan's repayment schedule, saves nothing
clio jobs bank-recon match --input bank-data.json      # bank reconciliation matcher, offline
clio magic create --file receipt.pdf                   # AI extracts, drafts the transaction
clio invoices search --query 'status:unpaid AND $500+' # structured per-entity search
clio ledger-find-fix preview --level TRANSACTIONS --input recode.json  # find & fix (recode) across record types
clio approvals approve <resourceId> --entity invoices  # approve a document waiting on you
clio sql preview "SELECT invoice_number, balance FROM invoices WHERE balance > 0 LIMIT 10"  # read-only pseudo-SQL
clio report-templates update "Board P&L" --set colorTheme=calm  # customize a report layout
clio pdf-templates update "Standard Invoice" --set colorTheme=calm  # change how invoices print
clio email-templates create --type INVOICE_PAYMENT_REMINDER --name "Gentle nudge" --subject "{{invoiceReference}} is due soon" --message-file nudge.txt --reminder BEFORE_DUE_DATE=3  # a payment reminder email
clio exports download --type profit-and-loss --template "Board P&L" --format PDF --start-date 2026-01-01 --end-date 2026-06-30
clio transaction-defaults update SALE --prefix SI --due-days 30  # invoice number format and default terms
clio modules list                                      # which features are switched on
clio navigate reports.profit-and-loss                  # deep link into the Jaz dashboard (offline)
```

Every command takes `--json` for structured output. Run `clio --help` for the full list, or `clio <group> --help` for one group.

Command groups by area:

- **Sales and purchases**: `invoices`, `bills`, `customer-credit-notes`, `supplier-credit-notes`, `sale-orders`, `purchase-orders`, `payments`, `unapplied-payments`, `approvals`, `drafts`, `schedulers`, `subscriptions`, `signature-profiles` (e-sign templates)
- **Ledger and banking**: `journals`, `cash-in`, `cash-out`, `cash-transfer`, `cashflow`, `bank`, `bank-rules`, `reconciliations` (`recon`), `ledger-find-fix`, `quick-fix`
- **Master data**: `accounts`, `contacts`, `contact-groups`, `items`, `purchase-items`, `catalogs`, `inventory` (`inv`), `tags`, `custom-fields`, `nano-classifiers`, `tax-profiles`, `currencies`, `currency-rates`, `capsules`, `data-transfers` (books in from Xero, QuickBooks, Sage or MYOB exports)
- **Claims**: `claims`, `claim-types`, `claim-profiles`, `posting-rules`, `employees`
- **Reports and data**: `reports`, `exports`, `export-records`, `report-templates`, `pdf-templates`, `pseudo-sql` (`sql`), `filing-submissions`, `background-jobs`
- **Organization**: `org`, `org-users`, `email-templates`, `references`, `transaction-defaults`, `modules` (`features`), `bookmarks`, `attachments`, `magic`, `jots`, `navigate` (`nav`), `help-center` (`hc`)
- **Registers**: `fixed-assets` (`fa`), `deferrals`, `leases`, `loans`
- **Job tools**: `jobs`
- **Setup and tooling**: `auth`, `init`, `update`, `versions`, `version`, `health`, `completion`, `schema`, `resolve`, `mcp`, `mcp-call`

### Foreign currency

Rates read **base→source**: `1` unit of your organization's base currency `= N` units of the
foreign one. Whether that matches how the rate was quoted to you depends on which side your base
currency is on: an SGD-base org quoting "1 USD = 1.35 SGD" has it backwards and needs `0.74`, while
a USD-base org quoting "1 USD = 56.5 PHP" already has it right and sends `56.5` unchanged.

You do not have to flip it. Pass the number as you have it and say which way it reads:

```bash
# "1 USD = 1.35 SGD", from a bank statement, on an SGD-base org
clio invoices create --currency USD --exchange-rate 1.35 \
  --rate-direction SOURCE_TO_FUNCTIONAL ...

# 0.74, straight out of clio currency-rates list
clio invoices create --currency USD --exchange-rate 0.74 ...
```

Omit `--exchange-rate` entirely to use the organization's stored rate, or the platform daily rate
when none is set.

## MCP server

572 tools for any AI agent that speaks MCP. Runs locally: no cloud, no ports.

> **No install at all?** Claude.ai, ChatGPT, Cowork, and Microsoft Copilot Studio can use Jaz through the hosted connector. Add `https://mcp.jaz.ai/mcp` as a custom connector and sign in with OAuth, no key. The local setup below is for terminal use, scripting, and editors that run MCP servers as local processes.

[Sign in](#auth) once on this computer first, then pin the organization with `--org`.

**Claude Code**

```bash
claude mcp add jaz -- npx -y jaz-clio@latest mcp --org oauth:<resourceId>
```

**Cursor · Windsurf** (VS Code uses a `servers` key instead of `mcpServers`; see the [repository README](https://github.com/teamtinvio/jaz-ai#local-mcp-server))

```json
{
  "mcpServers": {
    "jaz": {
      "command": "npx",
      "args": ["-y", "jaz-clio@latest", "mcp", "--org", "oauth:<resourceId>"]
    }
  }
}
```

To work across several organizations, leave `--org` out and name the organization on each call. With API keys, separate them by commas:

```json
{ "env": { "JAZ_API_KEY": "jk-org1-key,jk-org2-key" } }
```

## Skills

API rules from production testing (field-name maps, error recovery, response shapes) and job playbooks, installed into any agent project. No server involved.

```bash
clio init                     # auto-detect the agent, install skills + agent-rules
clio init --platform cursor   # explicit platform
clio init --no-rules          # skills only, skip the agent-rules file
```

`init` detects the agent (Claude Code, Codex, Copilot, Cursor, Antigravity, Gemini, Windsurf, Goose) and installs the right skill files. It also writes a one-page `jaz-agent-rules.md` to the file your platform reads on open (`CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md`, `.cursor/rules/jaz.mdc`, `.windsurf/rules/jaz.md`, or `GEMINI.md`), so every session starts with the tool-discovery flow and the API gotchas already loaded.

## Jaz Kit · run your practice

The workspace layer for closing real books, whether that is one company or fifty. Each company gets a folder that remembers its bank accounts, materiality, policies and where the last close stopped, so no session asks again.

```
/jk-setup             create a company workspace, connect it with OAuth
/jk-open acme         load its context, verify the connection
/jk-close 2026-06     run the close, resumable across sessions
```

Work is drafted first, and every record carries a link into Jaz for you to review. Work across several companies needs this CLI. Full guide: [Jaz Kit in the repository README](https://github.com/teamtinvio/jaz-ai#jaz-kit--run-your-practice).

## Help-center search

`search_help_center` and `clio help-center` send your question to Jaz's hosted help center (`mcp.jaz.ai`), which returns the passages that answer it. It covers every article on [help.jaz.ai](https://help.jaz.ai) and is refreshed twice a week. No sign-in and no extra key: your Jaz API key is not sent with the search.

## Privacy

Runs on your machine. Calls go to the Jaz API over HTTPS. No telemetry, no data collection.

## Support

[help.jaz.ai](https://help.jaz.ai) · build.with@jaz.ai

## License

[MIT](https://github.com/teamtinvio/jaz-ai/blob/main/LICENSE)
