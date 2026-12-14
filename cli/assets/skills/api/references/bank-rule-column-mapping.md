# Bank-rule column-value mapping (reconcileWithDirectCashEntry)

A bank rule's `reconcileWithDirectCashEntry` shortcut can resolve fields **per row** from a custom bank-statement column instead of hard-coding them. This is the "Set X by" capability: read a column, match its value, and resolve to a target (GL account, tax profile, nano-classifier, contact, or tag).

## Background: Bank Fields

The columns referenced by `columnKey` are **Bank Fields**: typed custom columns (`DATE` / `STRING` / `AMOUNT`) defined per bank account and captured when a statement is imported. They make any statement column (branch code, bank charge, cost centre, settlement ref) first-class: usable in a rule's **conditions** (matching) and in its **outputs** (the maps below). `AMOUNT` fields keep their sign; `amountSourceColumnKey` uses the **absolute** value.

Scope note: the maps here are the rule **outputs** (what `create_bank_rule` / `update_bank_rule` set via `configuration`). The rule **conditions** (which statement lines the rule matches) are a separate field, `searchFilter`, which those same tools now set directly: `{ version: 1, raw, parsed }`, and a rule without one is never suggested by magic reconciliation. See jaz-api skill rule 90d for the condition grammar. The older linked-search-shortcut path (`relatedSearchShortcutResourceIds`) was retired upstream and is not exposed by this API.

## ColumnValueMapConfig shape

Every `*Map` field below takes the same shape:

```jsonc
{
  "columnKey": "<camelCaseKeyOfTheCustomColumn>",   // the bank-statement column to read
  "mappings": [
    { "matchType": "EXACT",       "matchValue": "RENT",  "targetResourceId": "<uuid-or-tag-name>" },
    { "matchType": "CONTAINS",    "matchValue": "uber",  "targetResourceId": "<uuid>" },
    { "matchType": "STARTS_WITH", "matchValue": "INV-",  "targetResourceId": "<uuid>" },
    { "targetResourceId": "<uuid>" }                       // catch-all default (no matchValue); put LAST
  ]
}
```

- `matchType`: `EXACT` | `CONTAINS` | `STARTS_WITH`, compared **case-insensitively**. Omit `matchType`/`matchValue` for a catch-all default row.
- `mappings` are **ordered: the first matching row wins**. Always place the catch-all (blank `matchValue`) last.
- `targetResourceId` is a **resource UUID** for account/tax/classifier/contact maps, or the **tag NAME** (not a UUID) for `tagsMap`.

## Where each map field nests

Inside `configuration.reconcileWithDirectCashEntry`:

- On the shortcut itself:
  - `contactResourceIdMap`: "Set Contact by" (overrides `contactResourceId` when it resolves).
  - `tagsMap`: "Set Tag by" (appends a tag, target = tag NAME, in addition to static `tags`).
- On each `fixedAllocation[]` line:
  - `amountSourceColumnKey`, "Set amount by": take the line's amount from the **absolute value** of a custom AMOUNT column. **Replaces `amount`**: leave `amount` out when this is set (an `amount` sent with it is ignored).
  - `organizationAccountResourceIdMap`: "Set Account by" (in lieu of a static `organizationAccountResourceId`).
  - `taxProfileResourceIdMap`: "Set Tax by".
  - `classifierConfigMap`: "Set Classifier by" (target = nano-classifier / classifier class UUID; see `list_nano_classifiers`).

## Reference-string column tokens

`reference` (and `name`) also support custom-column tokens beyond `{{bankReference}}`/`{{bankPayee}}`/`{{bankDescription}}`:

- `{{column:<key>}}`: the column value, signed.
- `{{column_abs:<key>}}`: the absolute value (use for AMOUNT columns).

## Example

```jsonc
{
  "reconcileWithDirectCashEntry": {
    "amountAllocationType": "FIXED_AND_PERCENTAGE",
    "reference": "AUTO-{{column:category}}",
    "contactResourceIdMap": { "columnKey": "payee", "mappings": [{ "matchType": "CONTAINS", "matchValue": "acme", "targetResourceId": "<contact-uuid>" }] },
    "fixedAllocation": [
      {
        "amountSourceColumnKey": "amount",
        "organizationAccountResourceIdMap": {
          "columnKey": "category",
          "mappings": [
            { "matchType": "EXACT", "matchValue": "RENT", "targetResourceId": "<rent-acct-uuid>" },
            { "targetResourceId": "<suspense-acct-uuid>" }
          ]
        }
      }
    ],
    // Required under both types: what the fixed line leaves goes to suspense. A fixed amount above the entry's fails the rule for that entry.
    "percentageAllocation": [{ "organizationAccountResourceId": "<suspense-acct-uuid>", "amount": 100 }]
  }
}
```

Types live in `src/core/api/bank-rules.ts` (`ColumnValueMapConfig`, `ColumnValueMapEntry`). `configuration` is sent in full on every create/update (full replacement; see Rule 90b).
