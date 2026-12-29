# Error catalog

Every error code of the pseudo-SQL tools, and what to do about it.

## `validation_error` (the request)

The request itself is refused (length, type, basic shape) before the query is read.

| Message | Trigger | Recovery |
|---|---|---|
| `query must be a maximum of 16,384 characters in length` | Query > 16384 chars | Shorten the query. Hard cap; no override. |
| (others) | Malformed body | Inspect the `errors[]` list; fix the field named. |

## `PSEUDOSQL_PARSE_ERROR` (the syntax)

The query is not one valid statement.

| Message | Trigger | Recovery |
|---|---|---|
| `only a single SELECT statement is allowed per query` | Multi-statement input (`SELECT 1; SELECT 2;`) | Send statements one at a time. Trailing semicolon on ONE statement is fine. |
| `syntax error: at or near "<token>": syntax error` | Bad SQL syntax | Fix the query. The token in the message names the position. |
| `syntax error: lexical error: invalid hexadecimal numeric literal` | Hex-like fragment in identifier / string | Quote string literals; check identifier escaping. |

## `PSEUDOSQL_VALIDATION_ERROR` (what the query asks for)

The syntax is valid, but the query is not allowed: wrong verb, unknown table, no FROM, etc.

| Message | Trigger | Recovery |
|---|---|---|
| `only SELECT queries are supported` | DELETE / UPDATE / INSERT verb | Rewrite as SELECT. The DSL is read-only by design. |
| `a query must SELECT FROM at least one table` | `SELECT 1` (constant-only) | Add `FROM <table>` from the curated set. |
| `unknown table "<name>"` (note: lowercased) | Table not in curated schema | Call `get_pseudo_sql_schema` for the live inventory. Common typos: plural vs singular (`invoice` vs `invoices`), wrong case. |

## `PSEUDOSQL_DISABLED`

| Message | Trigger | Recovery |
|---|---|---|
| `The SQL query feature is not available.` | The SQL query feature is not available. | Do not rewrite the query. Use the report tools (`generate_trial_balance`, `generate_profit_and_loss`, the operational report family) and tell the user that SQL queries are not available. |

It is a 422 on `preview_pseudo_sql` and `export_pseudo_sql`, but nothing is wrong with the query, and no
setting in the organization changes it. `get_pseudo_sql_schema` can still list the tables, so a table in
the catalog does not prove that you can query it: only this error tells you.

## Export-specific terminal states

The `export_pseudo_sql` + `get_pseudo_sql_export` flow uses status enums (NOT error codes). Terminal states:

| Status | Meaning | Recovery |
|---|---|---|
| `COMPLETED` | Done; `downloadUrl` present | Fetch the URL immediately (it expires after about 15 minutes). |
| `FAILED` | Job errored mid-run; `error` field populated | Inspect `error`; rebuild the query and retry. |
| `EXPIRED` | Job result expired before fetch | Re-run via `export_pseudo_sql` with a fresh query. |

The pre-terminal states are `PENDING` and `RUNNING`; these are normal during polling.

## Edge cases

- **`truncated:true` is NOT an error.** It means "more rows match than were returned in this preview"; inspect `rowCount` vs your `LIMIT` to interpret. To get every row, switch to `export_pseudo_sql`.
- **`downloadUrl` 403 on fetch.** The link expired (about 15 minutes). Call `get_pseudo_sql_export(jobId)` again for a fresh URL.
- **Idempotency-Key reuse with different query.** Server returns the prior job's result; does NOT cross-check the new query body. If you're calling `export_pseudo_sql` directly with manual keys, treat the key as a per-intent token. `run_pseudo_sql_and_download` auto-keys from `sha256(query).slice(0,16)`, so dedup is query-tied.
- **TIMED_OUT from `run_pseudo_sql_and_download`.** Default timeout is 25s; the job is still alive. Retry via `get_pseudo_sql_export(jobId)`; the composite returns `jobId` so you can hand off.

## When to fall back to a different tool

If you hit `PSEUDOSQL_VALIDATION_ERROR: unknown table` repeatedly, the underlying data isn't in the curated schema:

- For canonical analytics reports → `download_export(exportType=...)`.
- For raw entity dumps (e.g., every invoice as a row) → `export_records`.
- For one-off entity lookups → `get_invoice` / `get_bill` / etc.
- For filtered listings with structured criteria → `search_invoices` / `search_bills` / etc.
