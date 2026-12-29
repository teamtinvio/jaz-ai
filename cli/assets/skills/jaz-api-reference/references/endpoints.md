# Jaz API Endpoint Reference

> Request/response examples for every Jaz API endpoint, one file per domain (index at the end).
> The conventions below apply to every endpoint. The jaz-api skill holds the rest: its SKILL.md indexes the numbered rules, its `errors.md` covers troubleshooting and its `field-map.md` name lookups.

---

## Base URL & Auth

```
Base URL: https://api.getjaz.com
Auth: OAuth through the configured CLI/MCP connection by default.
Optional API-key header: x-jk-api-key: <key>
Content-Type: application/json
```

---

## Date Format (All Endpoints)

**All dates must be `YYYY-MM-DD` strings** (e.g., `"2026-02-08"`).

- ISO datetime strings (e.g., `"2026-02-08T00:00:00Z"`) are REJECTED; bill payment validation returns "does not match 2006-01-02 format"
- Epoch milliseconds are REJECTED, with one exception: `POST /fixed-assets/bulk-upsert` takes `purchaseDate` and `depreciationStartDate` as epoch milliseconds and answers 400 to a date string (jaz-api rule 122)
- The OAS may declare some date fields as `integer/int64` (e.g., cash journals) but `YYYY-MM-DD` strings work in practice
- Production clients send all dates as `YYYY-MM-DD` via Python `date` type

**Timezone convention**: All business dates (`valueDate`, `dueDate`, `startDate`, `endDate`, etc.) are in the **organization's timezone**; no timezone conversion is needed, in either requests or responses. The DB stores epoch ms representing the org-local date. Only audit timestamps (`createdAt`, `updatedAt`, `action_at`) are UTC.

---

## Pagination (All List Endpoints)

All GET list endpoints and POST `/search` endpoints use **`limit`/`offset` pagination**, NOT `page`/`size`.

**IMPORTANT: `offset` is a page number (0-indexed), NOT a row-skip count.** `offset=0` returns the first page, `offset=1` returns the second page, etc. Example: `offset=2, limit=50` returns items 100 to 149.

**Exceptions, where `offset` is a 0-indexed ROW offset (next page = offset + limit):** `POST /generate-reports/general-ledger` and `templated-general-ledger`, the AR/AP details reports (`ar-details-report`, `ap-details-report`, `templated-ar-details-report`, `templated-ap-details-report`), `/purchase-items` (list and search), `GET /organization/currencies/{code}/rates`, and `POST /employees/payouts/search`. There, `offset=2, limit=50` returns items 2-51.

Paging one of these by page number reads overlapping windows: duplicates in, the rest never reached, while `totalElements` still looks right.

| Property | Value |
|----------|-------|
| **GET list endpoints** | `?limit=100&offset=0` (query params) |
| **POST /search endpoints** | `{ "limit": 100, "offset": 0 }` (JSON body) |
| **Default limit** | 100 (if omitted) |
| **Default offset** | 0 (first page) |
| **Max limit** | 1000 |
| **Min limit** | 1 |
| **Max offset** | 65536 |
| **Response shape** | `{ totalPages, totalElements, data: [...] }` |

**`page`/`size` are NOT supported**: sending `?page=0&size=100` is silently ignored (API returns default 100 items as if no params were sent). Always use `limit`/`offset`.

**POST /search sort requirement**: When `offset` is present in the body (even `offset: 0`), `sort` is required:
```json
{ "limit": 100, "offset": 0, "sort": { "sortBy": ["createdAt"], "order": "DESC" } }
```

---

## Success Status Codes (All Endpoints)

**Never branch on the exact 2xx; check `response.ok` (or `status < 300`) and read the body.** Every success carries the same `{ data: ... }` envelope regardless of code.

| Shape | Code |
|---|---|
| `POST` that creates a NEW record: `/invoices`, `/bills`, `/journals`, `/contacts`, `/items`, `/chart-of-accounts`, `/tags`, `/tax-profiles`, `/capsules`, `/bookmarks`, `/bank-records/:acct`, `/:type/:id/payments`, `/:type/:id/refunds`, `/organization[-]currencies/:code/rates`, `/scheduled/*`, `/magic/*`, `/sale-orders/:id/convert-to-invoice` (and the other `convert-to-*`), the fixed-asset disposal actions (`/discard-fixed-assets/:id`, `/mark-as-sold/fixed-assets`, `/transfer-fixed-assets`) | **201** |
| `PUT` (update), all 40 of them, no exceptions | **200** |
| `GET` (all), `DELETE` (all) | **200** |
| `POST /search`, `POST /bulk-upsert`, and action POSTs that mutate an EXISTING record (`/:id/request-changes`, `/:id/credits`, `/:id/attachments`) | **200** |
| Async batch kickoff (`/bulk-request-changes`, claims `bulk/*`) | **202** |
| Quick Fix / bulk partial failure | **207** (body shape identical to 200; check `failed[]`) |

**Changed 2026-08-10**: seven `PUT` endpoints moved 201 → 200: `/bills/{id}`, `/contacts/{id}`, `/nano-classifiers/{id}`, `/items/{id}`, `/journals/{id}`, `/scheduled/journals/{id}`, `/organization/currencies/{code}/rates/{id}`. Request shapes and response bodies are byte-identical; only the status changed. The same release corrected 114 published success codes that disagreed with what the endpoints actually returned, so the API reference now matches runtime everywhere. A client that asserted `status === 201` on an update breaks; one that checks `response.ok` does not.

---

## Safe Retries

A create can succeed although its answer never reaches you. Send it again as it is, and there can be two records. **Never repeat a failed create blindly**: send it with an `Idempotency-Key`, or look the record up first.

This section is for requests you send to the API yourself. With the MCP tools or `clio`, look the record up before you repeat a create.

### Send a create so that it can be repeated

1. Make a new key for each new request, such as a UUID (up to 255 bytes), and send it as `Idempotency-Key`. Keep the key with the exact bytes of the body.
2. On an invoice, send `reference` and not `autoReference`, so that you can find the invoice by it (jaz-api rule 104 says where a number comes from). A second invoice is refused with `DUPLICATE_SALE_REFERENCE` only if an invoice that is not a draft already has the reference. A draft that is not submitted for approval is always accepted.
3. After an unclear answer, send the same bytes to the same path with the same key, and add `Idempotency-Resend: true`. If the first request succeeded, you get its answer again.

### What to do with each answer

Take the first row that fits.

| Answer | What it means | Do |
|---|---|---|
| 200 to 299 | Done. `Idempotent-Replayed: true` marks the saved answer of the first request | Nothing. With `Idempotent-Replay-Truncated: true` the body holds only the IDs: GET the record. If it returned a `jobId`, follow the job ([section 23](./endpoints-bulk-edits.md#23-background-jobs)) |
| Any status with `Idempotency-Outcome: unknown` (such as 409 `idempotency_outcome_unknown`) | The record may exist | Wait the seconds in `Idempotency-Settles-In` if it is there, then look the record up. Count from the answer that sent you here, and do not send the request again with the same key: the wait can start again. Use a new key only if the record does not exist |
| 401 with `Idempotency-Outcome: not_run` | Refused at sign-in. This request created nothing, but an earlier one with the key may have | Sign in again, then send the same request with the same key. With a different API key, look the record up first: it does not share keys with the old one |
| 409 `idempotency_in_progress` | The first request is running, or its record may still be saving | Send the same request again after `Retry-After` |
| 503 `idempotency_unavailable` or `server_busy` | This request was not run, but an earlier one with the key may have been | Send the same request again after `Retry-After` |
| 429, any other 5xx, or no answer | Unclear | Send the same request again, after `Retry-After` if it is there |
| 422 `idempotency_key_reused` | The key belongs to a different request | For a new request, use a new key. If this is a corrected version of the first one, look the record up and use a new key only if it does not exist |
| 422 `idempotency_key_not_supported` | See "Where a key works" | Send it without the header. After an unclear answer, look the record up first |
| 413 | Too large, or too many records | Send fewer records at a time, each request with a new key |
| Any other 4xx | This request was refused, but an earlier one with the key may have created the record | Correct it and send it with the same key |

"The same request" means the same bytes, path and key, with `Idempotency-Resend: true`.

### Looking the record up

- **Wait before you trust an empty result.** A record can still appear up to 20 minutes after you last sent the request, and up to an hour if the request starts a background job.
- **If the request starts a background job, check the job too** ([section 23](./endpoints-bulk-edits.md#23-background-jobs)). While it is queued or processing, it can still create records.

### Where a key works

- **Takes a key**: `POST` requests that create something, such as documents, payments, refunds, journals, cash entries, contacts, items, order conversions, reconciliations and most bulk upserts.
- **Refuses a key (422)**: actions on a record that exists (approve, submit, void, Quick Fix), file uploads, a request over 2 MB, and a partner key. Some requests, such as payrun payouts and jots, take what makes a repeat safe in the body instead.
- **Ignores a key**: `GET`, `PUT`, `PATCH`, `DELETE`, searches, previews and calculators.
- **Its own rules**: the SQL export (jaz-pseudo-sql skill).
- A key counts for 7 days, for one user or API key, one organization and the exact path. A new API key is a new caller, so finish your retries before you replace one.

### Example

```js
// Node.js 18+. Save key and body before the first call. After a restart, call it again with sentBefore = true.
const sleep = (seconds) => new Promise((done) => setTimeout(done, seconds * 1000));

async function createInvoice(key, body, sentBefore = false) {
  for (let attempt = 0; attempt < 6; attempt++) {
    let res, text;
    try {
      res = await fetch("https://api.getjaz.com/api/v1/invoices", {
        method: "POST",
        headers: {
          "x-jk-api-key": process.env.JAZ_API_KEY,
          "Content-Type": "application/json",
          "Idempotency-Key": key,
          ...((sentBefore || attempt > 0) && { "Idempotency-Resend": "true" }),
        },
        body, // the same string every time
      });
      text = await res.text();
    } catch {
      await sleep(2 ** attempt); // no answer
      continue;
    }
    if (res.ok) return JSON.parse(text);
    if (res.headers.get("Idempotency-Outcome") === "unknown") {
      const wait = res.headers.get("Idempotency-Settles-In") ?? 0;
      throw new Error(`May exist: search for the reference after ${wait} seconds`);
    }
    const running = res.status === 409 && text.includes("idempotency_in_progress");
    if (!running && res.status !== 429 && res.status < 500) throw new Error(text); // refused
    const wait = Number(res.headers.get("Retry-After") ?? 2 ** attempt);
    if (wait > 60) throw new Error(`Send the same request again after ${wait} seconds`);
    await sleep(wait);
  }
  throw new Error("No clear answer yet: send the same request again later");
}
```

---

## Auto-Wrapping (NormalizeToArray)

Middleware on payment, credit, and refund endpoints automatically wraps a flat JSON object into an array. Both formats work:

| Endpoint | Array format (preferred) | Flat format (auto-wrapped) |
|----------|------------------------|---------------------------|
| `POST /invoices/:id/payments` | `{ "payments": [{...}] }` | `{ "paymentAmount": ..., ... }` → auto-wrapped to `{ "payments": [{...}] }` |
| `POST /bills/:id/payments` | `{ "payments": [{...}] }` | Same |
| `POST /invoices/:id/credits` | `{ "credits": [{...}] }` | Same |
| `POST /bills/:id/credits` | `{ "credits": [{...}] }` | Same |
| `POST /customer-credit-notes/:id/refunds` | `{ "refunds": [{...}] }` | Same |
| `POST /supplier-credit-notes/:id/refunds` | `{ "refunds": [{...}] }` | Same |

**Recommendation**: Always use the array format for clarity and consistency.

---

## Search and Field Aliases

Every `POST /api/v1/{resource}/search` takes `{ filter, sort, limit, offset }`. The request shape, every operator per field type, and each endpoint's filter and sort fields are in [search-reference.md](./search-reference.md); the `query` string syntax is in [search-syntax.md](./search-syntax.md).

Create and update endpoints accept alias field names (`issueDate` for `valueDate`, `name` for `tagName`, and so on). The complete alias table, with the endpoints each alias applies to, is jaz-api's `field-map.md` → Middleware Alias Table.

---

## Where each section lives

| Section | File |
|---------|------|
| 1. Organization | [endpoints-master-data.md](./endpoints-master-data.md) |
| 1b. Transaction Defaults (numbering and defaults per family) | [endpoints-master-data.md](./endpoints-master-data.md) |
| 2. Chart of Accounts | [endpoints-master-data.md](./endpoints-master-data.md) |
| 3. Tax Profiles | [endpoints-master-data.md](./endpoints-master-data.md) |
| 4. Currencies | [endpoints-master-data.md](./endpoints-master-data.md) |
| 5. Contacts | [endpoints-master-data.md](./endpoints-master-data.md) |
| 6. Items | [endpoints-master-data.md](./endpoints-master-data.md) |
| 7. Invoices | [endpoints-transactions.md](./endpoints-transactions.md) |
| 8. Bills | [endpoints-transactions.md](./endpoints-transactions.md) |
| 9. Journals | [endpoints-transactions.md](./endpoints-transactions.md) |
| 10. Cash Entries | [endpoints-transactions.md](./endpoints-transactions.md) |
| 11. Payments | [endpoints-transactions.md](./endpoints-transactions.md) |
| 12. Credit Notes | [endpoints-transactions.md](./endpoints-transactions.md) |
| 13. Tags | [endpoints-master-data.md](./endpoints-master-data.md) |
| 14. Custom Fields | [endpoints-master-data.md](./endpoints-master-data.md) |
| 14b. Inventory Items | [endpoints-master-data.md](./endpoints-master-data.md) |
| 14c. Cash Transfers | [endpoints-transactions.md](./endpoints-transactions.md) |
| 14d. Credit Note Refunds | [endpoints-transactions.md](./endpoints-transactions.md) |
| 14e. Contact Groups | [endpoints-master-data.md](./endpoints-master-data.md) |
| 14f. Organization Bookmarks | [endpoints-master-data.md](./endpoints-master-data.md) |
| 14g. Attachments | [endpoints-transactions.md](./endpoints-transactions.md) |
| 14h. Jaz Magic: Extraction & Autofill | [endpoints-banking-magic.md](./endpoints-banking-magic.md) |
| 15. Bank Records | [endpoints-banking-magic.md](./endpoints-banking-magic.md) |
| 16. Schedulers | [endpoints-schedules-reports.md](./endpoints-schedules-reports.md) |
| 16b. Subscriptions (Recurring Invoices with Auto-Proration) | [endpoints-schedules-reports.md](./endpoints-schedules-reports.md) |
| 17. Reports | [endpoints-schedules-reports.md](./endpoints-schedules-reports.md) |
| 18. Cashflow Transactions Search | [endpoints-banking-magic.md](./endpoints-banking-magic.md) |
| 19. Bank Records Search | [endpoints-banking-magic.md](./endpoints-banking-magic.md) |
| 20. Bank Records: JSON POST (Alternative) | [endpoints-banking-magic.md](./endpoints-banking-magic.md) |
| Catalogs (Experimental) | [endpoints-master-data.md](./endpoints-master-data.md) |
| Deposits (a flag on an account, not an entity) | [endpoints-banking-magic.md](./endpoints-banking-magic.md) |
| Fixed Assets (Experimental) | [endpoints-assets-payroll.md](./endpoints-assets-payroll.md) |
| Deferrals (prepaid expenses and deferred revenue) | [endpoints-assets-payroll.md](./endpoints-assets-payroll.md) |
| Leases (IFRS 16 lessee leases, hire purchase) | [endpoints-assets-payroll.md](./endpoints-assets-payroll.md) |
| Payrun settings and employee pay (pay types, payrun posting rules, pay profiles, employee pay details) | [endpoints-assets-payroll.md](./endpoints-assets-payroll.md) |
| Loans (borrowings; term and on demand) | [endpoints-assets-payroll.md](./endpoints-assets-payroll.md) |
| Inventory (read-only balances, no adjustment write path) | [endpoints-master-data.md](./endpoints-master-data.md) |
| 17. Quick Fix (Bulk Update) | [endpoints-bulk-edits.md](./endpoints-bulk-edits.md) |
| 17a. Ledger Find & Fix | [endpoints-bulk-edits.md](./endpoints-bulk-edits.md) |
| 18b. Transfer Trial Balance | [endpoints-transactions.md](./endpoints-transactions.md) |
| 19. Payment Record CRUD | [endpoints-transactions.md](./endpoints-transactions.md) |
| 19b. Invoice/Bill Sub-Resource Endpoints | [endpoints-transactions.md](./endpoints-transactions.md) |
| 19c. Request Changes | [endpoints-transactions.md](./endpoints-transactions.md) |
| 19d. Approve | [endpoints-transactions.md](./endpoints-transactions.md) |
| 20. Nano-Classifier CRUD | [endpoints-master-data.md](./endpoints-master-data.md) |
| 21. Scheduler GET/PUT/DELETE | [endpoints-schedules-reports.md](./endpoints-schedules-reports.md) |
| 22. Contacts Bulk Upsert | [endpoints-bulk-edits.md](./endpoints-bulk-edits.md) |
| 22a. Invoice, Bill and Credit Note Bulk Imports (with payment) | [endpoints-bulk-edits.md](./endpoints-bulk-edits.md) |
| 23. Background Jobs | [endpoints-bulk-edits.md](./endpoints-bulk-edits.md) |
| 24. Export Records | [endpoints-schedules-reports.md](./endpoints-schedules-reports.md) |
| 25. Jots (Judgment Journal) | [endpoints-transactions.md](./endpoints-transactions.md) |
| 26. Bank Rules CRUD | [endpoints-banking-magic.md](./endpoints-banking-magic.md) |
| 27. Unapplied Payments | [endpoints-transactions.md](./endpoints-transactions.md) |
| 28. Report Templates | [endpoints-schedules-reports.md](./endpoints-schedules-reports.md) |
| 29. Collaboration (Comments and Notifications) | [endpoints-transactions.md](./endpoints-transactions.md) |
| 30. PDF Templates | [endpoints-schedules-reports.md](./endpoints-schedules-reports.md) |
| 31. Email Templates | [endpoints-schedules-reports.md](./endpoints-schedules-reports.md) |
| 32. Signature Profiles (E-sign Templates) | [endpoints-schedules-reports.md](./endpoints-schedules-reports.md) |
| 33. Data Transfer (books in from another system) | [endpoints-master-data.md](./endpoints-master-data.md) |

---

*Last updated: 2026-12-29 (added Safe Retries, and Get Background Job in section 23). Previous: 2026-11-27 (added Data Transfer, section 33). Previous: 2026-11-26 (added PDF Templates, section 30, Email Templates, section 31, and Signature Profiles, section 32). Previous: 2026-11-25 (split by domain into the files indexed above). Previous: 2026-11-06 (Collaboration mentions are markup in `content`). Previous: 2026-11-05 (added Collaboration, section 29). Previous: 2026-09-24 (added Report Templates, section 28). Previous: 2026-09-23 (added Unapplied Payments, section 27). Previous: 2026-09-13 (added Bank Rules CRUD, section 26). Previous: 2026-07-11 (added Jots judgment journal, section 25). Previous: 2026-04-09, added Contacts bulk-upsert (22), Background Jobs search (23), Export Records (24). 2026-03-13: Payment record CRUD, nano-classifier, scheduler GET/PUT/DELETE.*
