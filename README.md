# Jaz AI · Fastest ledger for agents

<p align="center">
  <a href="https://github.com/teamtinvio/jaz-ai/releases"><img src="https://img.shields.io/github/v/release/teamtinvio/jaz-ai?style=for-the-badge&color=blue" alt="GitHub Release"></a>
  <img src="https://img.shields.io/badge/tools-572-blue?style=for-the-badge" alt="572 tools">
  <img src="https://img.shields.io/badge/API_rules-154-green?style=for-the-badge" alt="154 API rules">
  <img src="https://img.shields.io/badge/skills-7-purple?style=for-the-badge" alt="7 skills">
  <img src="https://img.shields.io/badge/jobs-11-teal?style=for-the-badge" alt="11 Jobs">
  <a href="https://github.com/teamtinvio/jaz-ai/blob/main/LICENSE"><img src="https://img.shields.io/github/license/teamtinvio/jaz-ai?style=for-the-badge&color=green" alt="License"></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/jaz-clio"><img src="https://img.shields.io/npm/v/jaz-clio?style=flat-square&logo=npm&label=CLI" alt="npm"></a>
  <a href="https://www.npmjs.com/package/jaz-clio"><img src="https://img.shields.io/npm/dm/jaz-clio?style=flat-square&label=downloads" alt="npm downloads"></a>
  <a href="https://github.com/teamtinvio/jaz-ai/stargazers"><img src="https://img.shields.io/github/stars/teamtinvio/jaz-ai?style=flat-square&logo=github" alt="GitHub stars"></a>
</p>

[Jaz](https://jaz.ai) is built for businesses, finance teams, and accountants. IFRS-first, multi-currency, multi-user by default. Invoicing, bills, payments, quotes & orders, bank reconciliation, fixed assets, leases, loans, prepaids and deferrals, inventory, expense claims, payroll, tax, reports, and period close, all available for read and write from Claude, Gemini, Codex, Copilot and Cursor. In ChatGPT, Jaz covers the areas its listing names. Tools load only when needed, so your agents stay lean and fast.

> Also fully compatible with [Juan Accounting](https://juan.ac) (same API surface).

## Contents

- [Install · 30 seconds](#install--30-seconds)
  - [Remote connector · no install](#remote-connector--no-install)
  - [Microsoft 365 Copilot · Copilot Studio](#microsoft-365-copilot--copilot-studio)
  - [OpenAI Responses API](#openai-responses-api)
  - [Local MCP server](#local-mcp-server)
  - [Skills only](#skills-only)
- [Sign in with OAuth](#sign-in-with-oauth)
  - [Choose the organization](#choose-the-organization)
  - [API keys and personal access tokens](#api-keys-and-personal-access-tokens)
  - [Your own application](#your-own-application)
- [Quick start](#quick-start)
- [What you get](#what-you-get)
  - [Skills, CLI, MCP](#skills-cli-mcp)
  - [What each skill teaches](#what-each-skill-teaches)
  - [How many tools is it?](#how-many-tools-is-it)
- [For accountants](#for-accountants)
- [Jaz Kit · run your practice](#jaz-kit--run-your-practice)
- [Troubleshooting](#troubleshooting)
- [Reference](#reference)
- [Privacy & security](#privacy--security)
- [Support](#support)
- [License](#license)

## Install · 30 seconds

| Your agent | Install |
|------------|---------|
| **Claude.ai · ChatGPT · Cowork** (hosted, no install) | Add `https://mcp.jaz.ai/mcp` as a custom connector and sign in. See [Remote connector](#remote-connector--no-install). |
| **Microsoft 365 Copilot · Copilot Studio** (hosted, no install) | Add `https://mcp.jaz.ai/mcp` as an MCP tool. See [Microsoft 365 Copilot](#microsoft-365-copilot--copilot-studio). |
| **OpenAI Responses API** (hosted, no install) | See [OpenAI Responses API](#openai-responses-api). |
| **Claude Code** | `/plugin marketplace add teamtinvio/jaz-ai`, then `/plugin install jaz-ai@jaz-plugins` |
| **Claude Desktop** | Install the `.mcpb` from the [latest release](https://github.com/teamtinvio/jaz-ai/releases/latest), then enter a Jaz API key in its settings |
| **Gemini CLI** | `gemini extensions install https://github.com/teamtinvio/jaz-ai` |
| **Cursor · Windsurf · VS Code (incl. GitHub Copilot) · OpenAI Codex CLI · Agents SDK** | Add the config in [Local MCP server](#local-mcp-server) |
| **Terminal** | `npm install -g jaz-clio && clio auth login` |

For a guided setup, copy the [Jaz agent setup prompt](agent-setup-prompt.md) and paste it into your agent. It helps you choose where to connect Jaz, handles installation, and guides you through sign-in.

The Claude Code plugin runs the MCP server bundled inside it (needs Node.js 18 or later on `PATH`), so a session starts it without an npm download, and the server version changes only when the plugin updates. To stay current, turn on auto-update for the `jaz-plugins` marketplace (`/plugin` → **Marketplaces**), or run `claude plugin update jaz-ai@jaz-plugins`.

### Remote connector · no install

Bring Jaz into **Claude** (claude.ai, Desktop, mobile, Cowork) and **ChatGPT** with no install and no API key in any config.

1. In Claude: **Settings → Connectors → Add custom connector** (ChatGPT: **Add a connector**).
2. Enter the URL `https://mcp.jaz.ai/mcp`.
3. Sign in with your Jaz account (email one-time code or passkey) and **Allow**.

One sign-in reaches **every organization you belong to**; name the organization in your request (e.g. *"in Acme Pte Ltd, list unpaid invoices"*). Bookkeeping only: it records entries and reads data. It moves no money.

### Microsoft 365 Copilot · Copilot Studio

Bring Jaz into Microsoft 365 Copilot through a Copilot Studio agent. Cloud to cloud: no install, no API key in any config.

1. In [Copilot Studio](https://copilotstudio.microsoft.com), open your agent and go to **Tools → Add a tool → New tool → Model Context Protocol**.
2. Enter the server name (Jaz), a short description, and the URL `https://mcp.jaz.ai/mcp`.
3. Authentication: **OAuth 2.0 → Dynamic discovery** → **Create** → **Next**.
4. On the **Add tool** dialog, select **Create a new connection**, sign in with your Jaz account, and **Allow**.
5. Select **Add to agent**, then publish the agent to Microsoft 365 Copilot or Teams as usual.

Same tool surface and per-call organization checks as the [remote connector](#remote-connector--no-install); the sign-in here uses OAuth 2.0 dynamic client registration. If your tenant restricts custom connectors, a Power Platform admin needs to allow this one.

**If sign-in fails with "Could not discover authorization server metadata":** choose **Dynamic** instead of **Dynamic discovery** in step 3, then enter `https://api.getjaz.com/oauth/authorize` as the Authorization URL and `https://api.getjaz.com/oauth/token` as the Token URL. Copilot Studio still registers itself, so you need no client ID or secret. Everything else is unchanged.

**Prefer a local install on the Microsoft stack?** Copilot Studio is cloud-only and cannot run local MCP servers. Use VS Code with GitHub Copilot Chat instead: the [VS Code config](#local-mcp-server) runs Jaz locally with the shared OAuth sign-in (or an optional API key), and `npx jaz-clio init --platform copilot` installs the skills to `.github/copilot-instructions.md`.

### OpenAI Responses API

The Responses API only accepts **HTTP MCP** (no stdio). Point it at the hosted connector:

```json
{
  "type": "mcp",
  "server_label": "jaz",
  "server_url": "https://mcp.jaz.ai/mcp",
  "headers": { "Authorization": "Bearer <your-oauth-token>" },
  "require_approval": "never"
}
```

The endpoint takes an OAuth token, not an API key. Obtain one through the [remote connector](#remote-connector--no-install) sign-in and pass it as a bearer token. To use an API key instead, run the [local MCP server](#local-mcp-server) with the OpenAI Codex CLI or Agents SDK.

### Local MCP server

For any host that runs MCP servers as local processes. Sign in once with `npx -y jaz-clio@latest auth login`, then add the server with your organization's ID in place of `<resourceId>` (`npx -y jaz-clio@latest auth organizations` lists them).

**OpenAI Codex CLI**:

```bash
codex mcp add jaz -- npx -y jaz-clio@latest mcp --org oauth:<resourceId>
```

**Claude Desktop, Cursor, Windsurf** and most other hosts (for the Agents SDK, pass the same `command` and `args`):

```json
{
  "mcpServers": {
    "jaz": {
      "command": "npx",
      "args": ["-y", "jaz-clio@11.5.1", "mcp", "--org", "oauth:<resourceId>"]
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`, also read by GitHub Copilot Chat) uses `servers` as the key:

```json
{
  "servers": {
    "jaz": {
      "command": "npx",
      "args": ["-y", "jaz-clio@11.5.1", "mcp", "--org", "oauth:<resourceId>"]
    }
  }
}
```

Pin `jaz-clio@11.5.1` for stability, or use `jaz-clio@latest` for automatic updates. To work across organizations, see [Choose the organization](#choose-the-organization).

### Skills only

No MCP, for any agent on the [Agent Skills](https://agentskills.io) standard:

```bash
npx jaz-clio init                  # auto-detects your agent
npx jaz-clio init --platform cursor
npx jaz-clio init --no-rules       # skills only, skip the agent-rules file
npx jaz-clio init --check          # exit 1 if the installed agent rules are out of date
```

Skills install to `.claude/skills/` (Claude Code) or `.agents/skills/` (Cursor, Copilot, Codex, Antigravity, Windsurf, Goose, Roo Code, Junie, Amp, and more).

`init` also writes a one-page block of agent rules to the file your platform reads when it opens the workspace: how to find a tool, the API rules that prevent most errors, and the registers to use for leases, loans, deferrals and fixed assets. The block sits between version-stamped markers (`<!-- BEGIN jaz-agent-rules vX.Y.Z -->` and `<!-- END jaz-agent-rules -->`), so running `init` again updates only that block and leaves your own rules as they are.

| Platform | Rules file |
|---|---|
| Claude Code | `CLAUDE.md` |
| Codex / Antigravity / Goose | `AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Cursor | `.cursor/rules/jaz.mdc` (auto-loaded via `alwaysApply: true`) |
| Windsurf | `.windsurf/rules/jaz.md` |
| Gemini CLI | `GEMINI.md` |

## Sign in with OAuth

OAuth is the default. Hosted connectors sign in inside the agent. For the CLI, local MCP, Claude Code plugin, or Gemini extension, run this on the computer that runs Jaz:

```bash
npx -y jaz-clio@latest auth login
```

The browser opens for sign-in and consent. Local tools share the saved session and refresh it automatically, so no key belongs in the MCP configuration. `auth logout` removes only the local session; revoke the grant in Jaz to remove server-side access.

- **Claude Desktop extension**: the exception. It is set up with an [API key](#api-keys-and-personal-access-tokens).
- **Free plan**: no API access, by sign-in or by key. Subscribe first.
- **Isolated agent sandbox**: browser sign-in needs a callback to the computer running Jaz. Set up the machine you intend to use, or use a hosted connector. Do not copy refresh tokens from another application.

### Choose the organization

- **One organization**: pin it with `--org oauth:<resourceId>` on every command and in the MCP config. `auth organizations --json` lists the IDs.
- **Several organizations**: leave `--org` out of the MCP config. The server then reaches every organization granted at sign-in, and each call names one with `org_id` (`list_organizations` returns them).
- **Agents signing in for you**: `auth login --json` returns the choices, then `auth select <resourceId> --json` picks one.

### API keys and personal access tokens

Optional. Create a key in Jaz under **Settings > Access Management > API Keys**.

- **Saved profile**: `auth add <key> --as <label>`, then `--org <label>`.
- **Environment**: `JAZ_API_KEY`. It accepts one key, several separated by commas (`jk-aaa,jk-bbb`) for several organizations, or a personal access token (`pat-...`).
- **Which one wins**: an explicit `--org` is used ahead of an inherited `JAZ_API_KEY`; without `--org`, the environment key is used. Do not combine `--api-key` with `--org`.

Never paste credentials into agent chat.

### Your own application

An application that calls the API directly uses the authorization-code flow with PKCE and refresh tokens:

| Step | URL |
|---|---|
| Register your callback, receive the client credentials | `https://api.getjaz.com/oauth/register` |
| Start consent | `https://api.getjaz.com/oauth/authorize` |
| Exchange or refresh tokens | `https://api.getjaz.com/oauth/token` |

Keep the client credentials private. For a single-organization integration, select the organization during consent. The API-key examples in the [OpenAPI spec](spec/openapi.yaml) show the optional key-based route.

Before you retry a request that creates something, read [Safe Retries](src/skills/jaz-api-reference/references/endpoints.md#safe-retries), so that a lost answer does not become a second record.

## Quick start

Skills load automatically when an agent works with Jaz. Describe what you need:

```
Close the books for Acme for January. Bank-recon DBS Current first.
Then file GST for Q1.
```

Or call the CLI directly:

```bash
clio auth login                    # once per computer
clio invoices list --json
clio loans preview-schedule --input loan.json --json
clio jobs payment-run outstanding --due-before 2025-01-31 --json
clio approvals approve <resourceId> --entity bills --json
clio sql preview "SELECT invoice_number, balance FROM invoices WHERE balance > 0 LIMIT 10"
clio ledger-find-fix preview --level TRANSACTIONS --input recode.json
clio report-templates list --json
clio report-templates update "Board P&L" --set pdfTitleConfigs.title="Board P&L" --json
clio modules list --json
clio navigate reports.profit-and-loss
```

The full command-group list is in the [CLI README](https://github.com/teamtinvio/jaz-ai/blob/main/cli/README.md#cli).

Or via MCP from any agent:

```
search_tools("anomalous bills")
  → download_export at rank 1
execute_tool("download_export", { exportType: "analysis-anomalous-bills" })
  → { fileName, fileUrl }
```

## What you get

### Skills, CLI, MCP

One binary plus markdown skills, in three layers that work together. Most installs (Claude Code plugin, Claude Desktop, Gemini extension) load skills and MCP together.

| Layer | What it is | Use it alone when |
|-------|------------|-------------------|
| **Skills** | Domain knowledge as markdown: API rules, job playbooks, migration guides | Your agent reads markdown but cannot call tools |
| **CLI** (`clio`, npm package `jaz-clio`) | 84 command groups, with `--json` for structured output | You write scripts, run CI, or work in a terminal |
| **MCP server** | The same operations as tools an agent can call. Local (`clio mcp`) or hosted ([remote connector](#remote-connector--no-install)) | Your agent takes accounting actions |

### What each skill teaches

| Skill | Content |
|-------|---------|
| **jaz-api** | 154 API rules, error catalog, field aliases, response shapes |
| **jaz-api-reference** | Request/response examples for every core endpoint, the endpoint catalog, search filters, syntax and enums |
| **jaz-cli** | The `clio` command surface, auth precedence, output formats, pagination |
| **jaz-conversion** | Xero / QuickBooks / Sage / MYOB / Excel migration, CoA mapping, FX, clearing accounts, TB verification |
| **jaz-jobs** | 11 job playbooks (month-end / quarter-end / year-end close, bank recon, document collection, GST/VAT filing, payment run, credit control, supplier recon, audit prep, FA review) |
| **jaz-pseudo-sql** | Read-only SQL over the curated reporting schema: ad-hoc questions, joins and aggregates, sync preview or async CSV export |
| **jaz-kit** | Multi-organization operator workspace: per-org context, resumable period closes, draft review queue, policies and rules |

### How many tools is it?

Every install below reaches the **same 572 operations**. Hosts have different context budgets, so the tool list shows 3, 65, or 572 entries. Nothing is missing from the shorter ones.

| Install | `tools/list` shows | Why |
|---|---|---|
| Claude Code plugin, `.mcpb`, Gemini, any [local MCP server](#local-mcp-server) | **3** meta-tools | `search_tools` → `describe_tools` → `execute_tool`. About 360 tokens of context instead of about 78KB |
| Remote connector, Microsoft 365 Copilot, OpenAI Responses API | 65 namespace tools | One tool per accounting area, with its operations documented inline (about 28.6k tokens) and no discovery round trip |
| `JAZ_MCP_FLAT=1` (either transport) | 572 tools | Every operation listed directly. Heaviest payload; enables per-tool read-only parallelism |

ChatGPT is different: it gets one tool per operation, for the areas its listing names.

Ask the agent **"what can you do?"** on any of them. It answers from the live capability map (`describe_capabilities`), never from the length of its tool list.

Built so that a model picks the right tool on the first call:

- **Tools that look alike say which one to use**, such as `download_export` and `export_records`. Enum values are listed inline.
- **Hints are honest**: every tool is marked as read-only, write or destructive.
- **Errors are structured**: a refused request (422) names the fields at fault, so the agent can correct it.
- **Search is built in**: `search_help_center` answers from the Jaz help center, and record searches take short queries such as `status:unpaid amount:>500 contact:Acme`.

## For accountants

Describe period work to any agent, as in the [Quick start](#quick-start). The agent follows the 11 job playbooks in the **jaz-jobs** skill. Three job tools do the heavy matching and listing: `clio jobs bank-recon match`, `clio jobs payment-run outstanding` and `clio jobs document-collection ingest`. Leases, loans, prepaid expenses, deferred revenue and fixed assets are kept in their registers (`clio leases`, `clio loans`, `clio deferrals`, `clio fixed-assets`), which build and post the schedule.

In Claude Code, nine commands walk the jobs that have real steps to follow:

| Command | What it runs |
|---------|--------------|
| `/jaz-recon` | Bank reconciliation: match, categorise, resolve |
| `/jaz-gst` | GST/VAT return prep: tax ledger review, discrepancies, filing summary |
| `/jaz-payment-run` | Batch bill payments by due date |
| `/jaz-credit-control` | Aged receivables, chase list, bad-debt assessment |
| `/jaz-supplier-recon` | Supplier statement vs AP ledger |
| `/jaz-audit-prep` | Reports, schedules and reconciliations for the auditor |
| `/jaz-fa-review` | Fixed asset register: depreciation, disposals, write-offs |
| `/jaz-doc-collect` | Scan and classify client documents for upload |
| `/jaz-migrate` | Migration from Xero, QuickBooks, Sage, MYOB or Excel |

Every one of them also works by just asking; the commands are a shortcut, not a requirement.

## Jaz Kit · run your practice

A close is not one conversation. Month-end runs eighteen steps over one to three days, and an accountant serving eight clients runs it eight times with eight different sets of bank accounts, materiality thresholds, and recurring accruals. Jaz Kit gives each organization a folder that remembers all of it.

```
/jk-setup             set up the kit, connect an organization
/jk-open acme         load its context, verify the connection
/jk-close 2026-06     run the close, resumable across sessions
/jk-review            approve the drafts waiting on you
/jk-status            every organization, what's due, what's pending
/jk-exit              journal the session, sweep scratch
```

**`/jaz-*` runs a workflow. `/jk-*` runs your practice.** Also `/jk-keys`, `/jk-policy`, `/jk-teach`, `/jk-save`, `/jk-help`.

```
~/Documents/Jaz Kit/
  orgs/<slug>/
    ORG.md                  bank accounts, materiality, recurring accruals, FY end
    policies/ rules/        how this organization works
    closes/2026-06/
      CLOSE.md              exactly where the close stopped
      workpapers/           the permanent audit file
```

Work is created as drafts and every record carries a link into Jaz, so you review in the UI and finalize when you're ready; the agent never posts live behind you. Interrupted closes resume where they stopped, and reconciliation steps verify against the ledger before retrying, so a crash never doubles a journal.

Each company's folder records its organization ID in ORG.md, and every call pins that ID (`--org oauth:<resourceId>`), so the folder you open decides which books you touch. OAuth sign-in lives outside the kit (`clio auth login`), so a kit shared through a private git repo carries the context and policies but never a credential. Existing workspaces that keep a company `jk-` key in the folder's gitignored `.env` still work as an optional route. (On a default Mac `~/Documents` syncs to iCloud, so such a key syncs too, bounded and revocable; set `JAZ_KIT_HOME` elsewhere to keep it off the cloud.)

**One organization per session, enforced.** Every call names its organization explicitly rather than relying on whichever one happens to be active. If something in your shell would silently override that choice (an exported `JAZ_API_KEY`, or several comma-separated keys), the command stops instead of posting to the wrong company's books.

Multi-organization work needs the CLI (`npm i -g jaz-clio`); a single organization works through MCP tools alone. Windows is supported by design but not yet verified; [tell us](mailto:build.with@jaz.ai) if you hit something.

Start with `/jk-setup`, or just say "set up Jaz Kit for my company"; the skill triggers the same flows in Codex CLI, Cursor, and Copilot, which have no slash commands.

> Slash commands share one global namespace across installed plugins, so `/jk-*` and `/jaz-*` could collide with another plugin using the same names. If that happens, ask for the flow in words instead ("open acme", "close the books for June"); it triggers on intent, not on the command name.

## Troubleshooting

### `command not found: clio`

Node.js is not installed, or npm's global bin directory is not on `PATH`.

```bash
node --version    # Need v18+. If missing, install LTS from https://nodejs.org
npm install -g jaz-clio
npm config get prefix    # e.g. /usr/local or ~/.nvm/versions/node/v22.x.x
export PATH="$(npm config get prefix)/bin:$PATH"   # Add to ~/.bashrc or ~/.zshrc
```

### Auth error / 401 Unauthorized

Missing, expired, or revoked authentication. Reconnect with `clio auth login`, then restart local MCP. If you use an API key, check in Jaz (**Settings > Access Management > API Keys**) whether it was regenerated, then save the new one with `clio auth add <key>`.

```bash
clio auth whoami
clio auth list                     # Confirm the right org is active
```

If you use env vars, set `JAZ_API_KEY` in the current shell or your MCP config's `env` block.

### Claude Desktop says "Server disconnected"

Jaz Accounting closes a moment after it starts, and turning it off and on or reinstalling it does not help.

1. **Update the extension to 5.60.1 or later.** Claude Desktop 2.110.0 closes any extension that starts a background copy of its Node.js runtime, and earlier versions of Jaz Accounting did that to check for updates.
2. **If the update has not reached you yet**, switch that check off, then fully quit and reopen Claude Desktop:

   ```bash
   # macOS
   mkdir -p ~/.config/configstore && printf '{"optOut":true}' > ~/.config/configstore/update-notifier-jaz-clio.json
   ```

   On Windows, create the file `%USERPROFILE%\.config\configstore\update-notifier-jaz-clio.json` containing `{"optOut":true}`.
3. **Still disconnecting?** The extension's own log only says the server closed. The reason is in Claude Desktop's main log:

   ```bash
   grep -a -E "Jaz Accounting|nodeHost|UtilityProcess" ~/Library/Logs/Claude/main.log | tail -40
   ```

   Send that output to build.with@jaz.ai.

### MCP not connecting

The config path is wrong, the command is wrong, or the server crashes on startup.

```bash
npx jaz-clio mcp --org oauth:<resourceId>   # Smoke-test the server (Ctrl+C to stop)
claude mcp list                    # Confirm Claude Code sees "jaz"
claude mcp add jaz -- npx -y jaz-clio@latest mcp --org oauth:<resourceId>
```

For Cursor, VS Code and Windsurf, compare the JSON with [Local MCP server](#local-mcp-server). Restart the server after a new sign-in or a configuration change.

### Skills not loading

Files are in the wrong path, or your agent doesn't auto-discover from there.

```bash
ls .claude/skills/                 # Claude Code
ls .agents/skills/                 # Agent Skills standard (Cursor, Copilot, etc.)
npx jaz-clio init                  # Re-install with auto-detection
```

Each skill folder must contain `SKILL.md` plus its reference files. Manual copies often miss subdirectories.

### `EACCES` permission denied on npm install

npm's global directory needs elevated permissions on macOS/Linux without nvm.

```bash
# Option A: nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
nvm install --lts && npm install -g jaz-clio

# Option B: fix npm permissions
mkdir -p ~/.npm-global && npm config set prefix ~/.npm-global
export PATH="$HOME/.npm-global/bin:$PATH"   # Add to ~/.bashrc or ~/.zshrc
npm install -g jaz-clio
```

### Stale data after switching organization

You ran `clio auth switch` or `clio auth select`, but the MCP server still uses the previous organization, because it chose one when it started. Restart the server, or [pin the organization or work across several](#choose-the-organization).

```bash
# In Claude Code: remove and re-add
claude mcp remove jaz && claude mcp add jaz -- npx -y jaz-clio@latest mcp --org oauth:<resourceId>

# In Cursor / VS Code: restart the editor or reload MCP servers
```

## Reference

- **[Operating guidance](CONTEXT.md)** · rules for agents at work: load the organization first, search before you create, draft first
- **[CLI README](https://github.com/teamtinvio/jaz-ai/blob/main/cli/README.md)** · commands, flags, foreign currency
- **[Skills source](src/skills/)** · every skill as markdown
- **[OpenAPI spec](spec/openapi.yaml)** · the REST API, updated with releases
- **[Changelog](CHANGELOG.md)** · release notes

<details>
<summary><strong>What's inside · skill file catalog</strong></summary>

### jaz-api

| Reference | Content |
|-----------|---------|
| `SKILL.md` | Entry point: invocation path, reading order, and the rule index |
| `rules-*.md` (4 files) | 154 API rules: auth, IDs, dates, FX, payments, field aliases, response shapes, bulk upserts, reconciliation, drafts |
| `errors.md` | Error catalog with root causes and fixes |
| `field-map.md` | Intuitive name → actual field name mapping |
| `dependencies.md` | Resource creation order (currencies → CoA → transactions) |
| `feature-glossary.md` | Business context per feature |
| `claims.md` | Employee-expense claims: records, lifecycle, bulk actions, types/profiles/posting-rules, conversion, payouts |
| `orders.md` | Sale quotes/orders and purchase requests/orders: the pre-invoice/pre-bill pipeline |
| `bank-rule-column-mapping.md` | Bank-rule column-value mapping: resolve fields per statement row from a custom column |
| `report-templates.md` | Report templates: layouts, packs, defaults, and which edits each report type accepts |
| `pdf-templates.md` | PDF templates: the print layout of each document type, layout changes, defaults, styles, page order |

### jaz-api-reference

| Reference | Content |
|-----------|---------|
| `SKILL.md` | Entry point: which file answers which lookup, and the pointer back to jaz-api for the rules |
| `endpoints.md` + `endpoints-*.md` (6 files) | Conventions every endpoint shares, including safe retries, then request/response examples for every core endpoint, one file per domain |
| `full-api-surface.md` | Endpoint catalog by resource, limits, platform features |
| `search-reference.md` | Filter fields, sort fields, operators for 25 search endpoints |
| `search-enums.md` | Valid enum values for every searchable filter field, by entity |
| `search-syntax.md` | Structured-search DSL: operators, precedence, and edge cases |

### jaz-jobs (11 job playbooks)

| Reference | Content |
|-----------|---------|
| `SKILL.md` | 11 jobs, when to use each, the operations they run |
| `building-blocks.md` | Shared concepts: accounting periods, lock dates, period verification |
| `month-end-close.md` | 5 phases, ~18 steps. Foundation for all period closes. |
| `quarter-end-close.md` | Monthly + quarterly extras (GST/VAT, ECL, bonus accruals) |
| `year-end-close.md` | Quarterly + annual extras (true-ups, dividends, CYE rollover) |
| `bank-recon.md` | Match, categorize, resolve unreconciled items |
| `bank-match.md` | 5-phase cascade matcher (1:1, N:1, 1:N, N:M) |
| `document-collection.md` | Local + cloud (Dropbox / Drive / OneDrive) doc capture |
| `gst-vat-filing.md` | Tax ledger review, discrepancy check, filing summary |
| `payment-run.md` | Select bills by due date, process payments |
| `credit-control.md` | AR aging review, overdue chase list, bad debt |
| `supplier-recon.md` | AP vs supplier statement reconciliation |
| `audit-prep.md` | Compile reports, schedules, reconciliations for auditor |
| `fa-review.md` | Fixed asset register review, disposal/write-off |

### jaz-conversion

| Reference | Content |
|-----------|---------|
| `SKILL.md` | Conversion domain knowledge, clearing account pattern, FX handling |
| `mapping-rules.md` | CoA, contact, and tax code mapping rules |
| `option1-full.md` | Full conversion (all transactions FY + FY-1) |
| `option2-quick.md` | Quick conversion (opening balances at FYE) |
| `file-types.md` | Supported file formats and detection heuristics |
| `edge-cases.md` | Platform-specific quirks (Sage 300, Xero rounding) |
| `verification.md` | Trial balance comparison and verification checklist |
| `file-analysis.md` | Excel/CSV structure analysis and smart detection |

</details>

## Privacy & security

**On your machine** (CLI, local MCP, Claude Code plugin, Claude Desktop and Gemini extensions): API calls go directly from your machine to the Jaz API over HTTPS. No telemetry. OAuth tokens are kept in `~/.config/jaz-clio/oauth.json` and optional API-key profiles in `~/.config/jaz-clio/credentials.json`, both private to you.

**Hosted remote connector** (`mcp.jaz.ai`): requests run on our server over HTTPS. You connect with OAuth 2.1 + PKCE, so the agent holds a scoped, time-limited token tied to your account, never your password or an API key. Access to an organization is checked on every call.

Full policy: [jaz.ai/legal](https://jaz.ai/legal). Vulnerability disclosure: [SECURITY.md](SECURITY.md).

## Support

- **Help center**: [help.jaz.ai](https://help.jaz.ai)
- **Email**: build.with@jaz.ai

## License

[MIT](LICENSE) · Copyright (c) 2026 Jaz · Clio is a registered trademark.
