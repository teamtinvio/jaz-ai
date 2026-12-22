# Document Collection

> Scan + classify client docs (invoices, bills, credit notes, bank statements) from local dirs or cloud links (Dropbox, Google Drive, OneDrive); decrypt encrypted PDFs (local install with `qpdf` only); upload via Jaz Magic. Walk the steps below in order, calling the named platform tools directly. (`classify_documents` does the local/cloud scan; `extract_documents` uploads what it found.)

## Tools this job uses

### Platform tools
- **`create_transaction_from_document(businessTransactionType: 'BILL'|'INVOICE'|'CUSTOMER_CREDIT_NOTE'|'SUPPLIER_CREDIT_NOTE', sourceUrl)`**: step 4: OCR + line-item extraction + contact + CoA suggestion. Creates a DRAFT transaction asynchronously and returns a workflow id, not the record. Per file: the file attached to the call, or a `sourceUrl`.
- **`finalize_bill(...)` / `finalize_invoice(...)` / `finalize_customer_credit_note(...)`**: step 5: finalize practitioner-reviewed Magic-extracted DRAFTs.
- **`import_bank_statement(accountResourceId, sourceUrl | attached file)`**: step 6: bank statements (CSV / OFX / PDF); creates bank records pending reconciliation per `bank-recon.md`.
- **`wait_for_magic_workflows(workflowIds: [...], maxWaitSeconds?, pollIntervalSeconds?)`**: step 7: wait on the workflow ids from `create_transaction_from_document` / `extract_documents` until each is terminal (a draft created, or failed).

### Collection tools
- **`classify_documents(source: <link>)`**: step 2 ingest cloud: a Dropbox / Google Drive / OneDrive shared link or a direct .zip link, fetched by the Jaz server; or a .zip attached to the call. Recursive folder traversal. Returns a manifest (per-file `{filename, folder, documentType, confidence, encrypted, reason}` + `summary`) and a `collectionId`. Creates nothing.
- **`classify_documents(source: <local-dir>)`**: step 2 ingest local: works only when the tool runs on the practitioner's own machine (a local install); on a hosted connector, zip the folder and attach it, or share it as a cloud link.
- **`extract_documents(collectionId, documentTypes?, bankAccountId?)`**: steps 4 + 6 in one call: uploads each classified file to Jaz Magic (bills, invoices, credit notes) or the statement import (bank statements; `bankAccountId` required then). Returns workflow ids and `whereToSee[]`.
- **step 3 decryption needs a local install with `qpdf`.** On a local install, the same `classify_documents` call detects password-protected PDFs and decrypts them via `qpdf`; if `__pw__<password>` is in the filename, it extracts and uses the password. On the hosted connector, `classify_documents` runs on the Jaz server, which has no `qpdf`: decrypt the files before sharing them, or send each decrypted file to `create_transaction_from_document`.

### External dependencies
- **`qpdf`** binary: required for encrypted PDF decryption, and only available on a local install. There, ingest detects encryption and invokes qpdf; if qpdf is missing, surface the install instruction (`brew install qpdf` on macOS, `apt-get install qpdf` on Linux). On the hosted connector the server has no qpdf: the client decrypts the files before sharing them.

### Cross-references
- Run at the start of the month-end close (collecting late-arriving bills) and during initial client setup (first doc collection from prior firm + first month).
- Sibling jobs: `bank-recon.md` (consumes bank statements imported here), `audit-prep.md` step 13 (data exports vs documents traceability).
- Payload shapes: each operation's own parameters (`describe_capabilities` with `namespace: 'document_ai'`; on the connector, `capabilities_read`).

---

## Steps

Walk steps 1-8 below.

## Step 1: Identify the source

Source can be:
- Local directory: `./client-docs/2025-01/` (most common, after practitioner downloads from email)
- Dropbox shared link: `https://www.dropbox.com/scl/fo/<token>/<folder>?dl=0`
- Google Drive shared link: `https://drive.google.com/drive/folders/<folder-id>`
- OneDrive shared link: `https://1drv.ms/f/s!<token>`

Use the org's preferred source if the user has one in mind; otherwise ask.

## Step 2: Ingest

```
classify_documents(source: <source>)   // or a .zip attached to the call
```

Returns a `collectionId` and per-file:
```json
{
  "filename": "Acme Inv 2025-01-15.pdf",
  "folder": "bills",
  "documentType": "BILL" | "INVOICE" | "CUSTOMER_CREDIT_NOTE" | "SUPPLIER_CREDIT_NOTE" | "SALE_QUOTE" | "SALE_ORDER" | "PURCHASE_REQUEST" | "PURCHASE_ORDER" | "BANK_STATEMENT" | "UNKNOWN" | "SKIPPED",
  "confidence": "auto" | "user" | "forced",
  "sizeBytes": 124321,
  "encrypted": false,
  "merged": false,
  "reason": "<why a file was skipped or left unclassified>"
}
```

Classification heuristics:
- By the FOLDER name each file sits in, not the file name: `invoices/` / `sales/` → INVOICE; `bills/` / `purchases/` → BILL; `supplier credit/` / `sales credit/` → the credit notes; quote / order / purchase request folders → those types
- A file in an unrecognised folder comes back unclassified with a `reason`; `type` forces one type on every file
- If nothing is extractable, the result carries a `hint`: relay it and do not call `extract_documents`

Keep the ingest result for the period.

## Step 3: Decrypt encrypted PDFs (if any)

For files where `encrypted: true`:

On the hosted connector: the Jaz server has no `qpdf`, so encrypted files cannot be decrypted there. Ask the practitioner to decrypt them before sharing, or to send each decrypted file to `create_transaction_from_document`; continue with the rest of the batch.

On a local install with `qpdf`, nothing extra to call: the step 2 `classify_documents` call already handled them. Decryption flow:
- Filename `Bill_Invoice__pw__supersecret.pdf` → ingest extracts `supersecret` from `__pw__<password>` token, invokes `qpdf --password=supersecret --decrypt` to a temp file.
- Filename without `__pw__` → surface to practitioner: "File `<name>` is encrypted; provide password OR rename file with `__pw__<password>` token to enable auto-decryption."
- `qpdf` binary missing → surface install instruction; halt this file but continue rest of batch.

Decrypted files replace the original in the ingest manifest; original kept for audit trail.

## Step 4: Upload via Jaz Magic

For the files classified as a bill, invoice or credit note (`documentType`):

```
extract_documents(collectionId: <from step 2>, documentTypes: ['BILL', 'INVOICE', 'CUSTOMER_CREDIT_NOTE', 'SUPPLIER_CREDIT_NOTE'])
# OR per file:
create_transaction_from_document(
  businessTransactionType: 'BILL',
  sourceUrl: <file URL>   // omit when the host attaches the file to the call
)
```

Jaz Magic specifics:
- Processing is async: both calls return workflow ids, not records. `extract_documents` also returns `whereToSee[]`: the screen each landed type appears on, with its uploaded / failed split. Relay those links and say the drafts are still arriving.
- Wait via `wait_for_magic_workflows(workflowIds: [<ids>])` until each workflow is terminal (step 7). If a result says it runs in the background, do not poll: its result arrives by itself.
- A workflow that created its transaction points at the DRAFT bill / invoice / credit note
- Magic does: OCR + line-item extraction + contact matching (creates new contact if no match) + CoA mapping suggestion + tax-profile suggestion

## Step 5: Practitioner review + finalize

For each Magic-extracted DRAFT:

```
get_bill(resourceId: <bill id>)  # or get_invoice / get_customer_credit_note
```

Surface to practitioner: extracted contact, line items, totals, suggested GL coding, tax profile. Practitioner reviews + adjusts any miscoding via `update_bill(...)` if needed.

When approved:
```
finalize_bill(resourceId: <id>)
# OR for batch:
bulk_finalize_drafts(items: [{type: 'bill', resourceId: <id>}, ...])
```

## Step 6: Bank statement import

For files classified as `BANK_STATEMENT`:

Resolve target bank account:
```
list_bank_accounts()  # or search_accounts(filter: {accountType: 'Bank Accounts'})
```

Match by name + currency to the statement (typically the bank logo + account number in the PDF header gives the practitioner the right account).

```
extract_documents(collectionId: <from step 2>, documentTypes: ['BANK_STATEMENT'], bankAccountId: <bank id>)
# OR per file:
import_bank_statement(
  accountResourceId: <bank id>,
  sourceUrl: <statement file URL>   // or a file attached to the call (max 10 MB)
)
```

Processing is async. `extract_documents` returns workflow ids (read them with `wait_for_magic_workflows`, step 7) and `whereToSee[]`. A per-file `import_bank_statement` is a Jaz Magic upload too: its result's `validFiles[].workflowResourceId` goes into the same wait (step 7).

Imported bank records are PENDING reconciliation; feed into `bank-recon.md` job for matching.

## Step 7: Async polling

For the workflow ids from steps 4 + 6:

```
wait_for_magic_workflows(workflowIds: [<all workflow ids>], maxWaitSeconds: 120)
```

It returns each workflow's status plus the still-pending ids; if any are still pending when the wait ends, call again with those ids.

Include the `workflowResourceId` of each per-file `import_bank_statement` in the same call.

For failed Magic workflows: file may be unreadable (corrupted PDF, image-only without OCR support, password issue post-decryption). Surface to practitioner; manual posting required for that file.

## Step 8: Save audit trail

Per file processed: capture `{filename, folder, documentType, workflowId, resultingResourceId, finalizedTimestamp}` in a per-period audit record.

Auditor sample-test traces from a posted bill back to the source PDF. Audit trail makes that trivial.

---

## Common error classes and recovery

| Source | Error | Recovery |
|--------|-------|----------|
| Step 2 ingest | Cloud link returns 404 / shared-link expired | Practitioner re-shares link; re-run ingest. |
| Step 2 ingest | Local directory empty | Confirm the staging directory with the user; the path may be wrong. |
| Step 3 decryption | `qpdf` binary missing | Local install: `brew install qpdf` (macOS) / `apt-get install qpdf` (Linux), then re-run `classify_documents`. Hosted connector: the server has no qpdf; decrypt the files before sharing, or send each decrypted file to `create_transaction_from_document`. |
| Step 3 decryption | Password wrong (file remains encrypted) | Surface to practitioner with the file path. Manual decryption + re-ingest. |
| Step 4 Magic | 422 `unsupported_file_type` | Convert to PDF / JPG first. Excel / Word formats not supported by Magic OCR. |
| Step 4 Magic | Workflow still pending after > 5 minutes | Magic queue is backed up. Call `wait_for_magic_workflows` again with the pending ids; consider manual posting if blocking close. |
| Step 4 Magic | Low-confidence extractions | Review each in step 5; practitioner overrides. Magic confidence < 0.7 = manual review required. |
| Step 5 review | Wrong contact assigned | `update_bill(resourceId: <bill id>, ...)` does not take `contactResourceId`: delete the draft and re-create it against the correct contact, then finalize. |
| Step 5 review | Wrong line-item GL | `update_bill(lineItems: [<corrected>])` before finalize. |
| Step 6 bank import | 422 `bank_format_unsupported` | Bank format not supported (some niche banks). Manual `add_bank_records(accountResourceId, records: [...])` per statement line. |
| Step 7 polling | Workflow or import job still pending > 10 minutes | Escalate; usually a Magic backend issue. |

---

## Tips

- **Cloud ingest > local.** Practitioners often have client docs in shared Dropbox folders. Ingesting directly from the link skips the manual download step.
- **Encrypt convention.** `__pw__` token in filename is a safe workaround when forwarding password-protected client PDFs. Share this convention with the client during onboarding.
- **Magic confidence bands.** > 0.85 = auto-finalize after light review; 0.70-0.85 = practitioner-review-then-finalize; < 0.70 = manual posting (Magic was wrong about something material).
- **Bank statement import** is the highest-leverage path. A 1-min import handles 50-200 bank records. Manual entry for the same is hours.
- **Keep a per-month audit record** of every processed file (source path → resulting transaction). It is a lightweight audit pack the auditor can trace instantly.

---

## Cross-references

- `month-end-close.md` step 2: run at the start of the monthly close to capture late-arriving bills.
- Initial client setup: run during onboarding; the first batch is often large (prior-firm export + current month).
- `bank-recon.md`: consumes the step 6 bank-statement imports.
- `audit-prep.md` step 13: XLSX exports plus the per-file audit record give the auditor full traceability.
