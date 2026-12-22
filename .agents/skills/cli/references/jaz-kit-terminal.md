# Jaz Kit in a terminal: API keys, scheduled runs, personal commands

The terminal-only parts of a Jaz Kit workspace (the jaz-kit skill). The connector signs in with OAuth and has no keys, so none of this applies there. OAuth through `clio auth login` is the default in a terminal too; a per-company API key is optional, and existing key-based workspaces stay supported.

---

## Per-company API key

Each company that uses a key keeps exactly one line in a gitignored file inside its folder:

```
orgs/<slug>/.env
```

```
JAZ_API_KEY=<paste this company's Jaz API key here>
```

Rules:

- **Never read, print or echo the value**, and never take a key through chat, a message or an error. The user pastes it into the file. `jk-` strings are redacted on sight.
- **Source the file in the same shell command as each CLI call**, with no organization selector:

  ```
  set -a; . "orgs/<slug>/.env"; set +a; <the command>
  ```

- **Do not mix key overrides with organization selectors.** `--api-key` with `--org`, or `JAZ_API_KEY` with `JAZ_ORG`, is refused (see Auth Precedence in `SKILL.md`). An OAuth workspace selects with `--org oauth:<resourceId>` instead and has no `.env`.
- **Keep `.env`, `*.env` and `.env.*` in the kit's `.gitignore`**, written before `git init`. A bare `.env` pattern misses a stray copy or a `.env.backup`.
- Keys placed in a cloud-synced folder (the default `~/Documents/Jaz Kit` syncs to iCloud on a Mac) sync with it. OAuth tokens never go in the kit.
- Verify the key resolves to ORG.md's `organization_id`: `clio org info --json` from the same sourced command, compared with the recorded `resourceId`. Stop on a mismatch.

### Moving a key workspace to OAuth

Verify access to the recorded organization through OAuth first (`clio auth login`, then a scoped call with `--org oauth:<organization_id>`). Then stop sourcing its `.env`, and keep the old key until the user chooses to remove it.

### Sharing a kit across a team

The `.env` files are gitignored, so they never travel with the repository. Colleagues who choose key access create their own `orgs/<slug>/.env`.

---

## keys: connect, check, rotate

Triggers: "add a key", "rotate the key", "my key stopped working". The `/jk-keys` command in Claude Code lands here.

Through the connector there is no key: reconnect the connector and verify the organization with `get_organization`. With OAuth in a terminal, run `clio auth login` and verify the organization; no key file is involved.

For a company on the key route, everything is editing the one line in `orgs/<slug>/.env`. **Never display a key value, and never take one through chat; the user pastes into the file.**

- **Check**: source the file and make a live `clio org info --json` call from the same shell command; success means the key is valid and names the company; `401` means it is wrong or revoked.
- **Add / repair** (empty or missing key): tell the user the path and the line to paste (`JAZ_API_KEY=<their key>`), then run the check.
- **Rotate**: create the new key in the Jaz UI first. Have the user replace the `JAZ_API_KEY=` line in `orgs/<slug>/.env`. Run the check. Only once it passes, revoke the old key in the UI. Never revoke before the replacement verifies; a `jk-` key is org-scoped, so an old and new key for the same company coexist until the old one is retired.
- **Revoked / stopped working**: same as rotate (new key in the UI, paste over the line, check).

---

## Scheduled runs

A cron job has no chat to paste into. Point its runner at the workspace file directly with the same loader (`set -a; . "orgs/<slug>/.env"; set +a;` before the command). Never run it under `set -x`, and never `echo` the variable. It is the same file a person uses; nothing separate to manage.

---

## Personal commands for a taught procedure (Claude Code)

After the jaz-kit **teach** flow writes `skills/<name>.md`, offer in Claude Code to mirror it as a personal command in `~/.claude/commands/` that points at the skill file; do not duplicate the content. Other agents reach it through the skill file, so never make the command the only copy. Personal commands share one global namespace with every installed plugin, so prefix the filename with the organization slug (`acme-donor-report.md`, not `donor-report.md`); an unprefixed generic verb can shadow a shipped command.
