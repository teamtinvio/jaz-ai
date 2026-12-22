---
description: "Check an organization's connection, or manage its optional API key"
argument-hint: "[check | add | rotate]"
---

# Manage keys

OAuth is the default connection: to reconnect, run `clio auth login` and verify the organization; no key file is involved. For a company on the optional API-key route, follow the key flow in the `jaz-cli` skill (`references/jaz-kit-terminal.md`), which also holds the credential model.

## Usage

```
/jk-keys
/jk-keys rotate
```
