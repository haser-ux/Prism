# Contributing to the Error Taxonomy

The error taxonomy is a community-contributable database of every known Soroban host error. It's the easiest way to contribute to Grat — no Rust knowledge required!

## File Location

Taxonomy files are in `crates/core/src/taxonomy/data/`, one file per error category:

- `budget.toml`, `storage.toml`, `auth.toml`, `context.toml`, `value.toml`
- `object.toml`, `crypto.toml`, `contract.toml`, `wasm.toml`, `events.toml`

## How to Contribute

1. Find the TOML file for the error category
2. Add or improve an entry (see Entry Format below)
3. Submit a PR

## Entry Format

```toml
[[errors]]
id = "host.category.error_name"
category = "category"
code = 0
name = "ErrorName"
severity = "Error"
summary = "One-sentence description."
detailed_explanation = """Multi-paragraph explanation."""

[[errors.common_causes]]
description = "Root cause description"
likelihood = "high"  # high | medium | low

[[errors.suggested_fixes]]
description = "Fix description"
difficulty = "easy"  # easy | medium | hard
requires_upgrade = false
```

## Copy Review Checklist

Apply this checklist to every `description` field before submitting a taxonomy PR. Each criterion must pass for the entry to be merged.

- **Verb-first phrasing** — the description starts with an imperative verb (`Add`, `Open`, `Confirm`, `Check`, `Pass`). Passive constructions like "The account should be…" or "It is recommended to…" are not accepted.
- **Concrete action** — the developer can follow the instruction without guessing. Replace "ensure X is correct" with the specific step: "set `X` to the value returned by `stellar account info`."
- **Technical precision** — error codes, function names, field names, and CLI commands stay in backtick code spans (e.g. `` `ERR_ZERO_BALANCE` ``, `` `transfer` ``, `` `stellar account info` ``). Do not paraphrase or expand them.
- **Single responsibility** — one instruction per description field. If two actions are both required, split them into two `[[errors.suggested_fixes]]` entries.
- **Plain language** — avoid jargon that isn't defined elsewhere in these docs. Words like "instantiate", "propagate", or "lifecycle" should be replaced with plainer alternatives unless no simpler word conveys the same meaning.

### Example

**Poor entry** — passive, vague, missing code spans:

```toml
[[errors.suggested_fixes]]
description = "Ensure that the addresses provided exist and are active on the target network"
difficulty = "medium"
```

**Rewritten entry** — verb-first, concrete, identifiers in code spans:

```toml
[[errors.suggested_fixes]]
description = "Confirm each address you're passing exists on the network by querying it with `stellar account info`."
difficulty = "medium"
```
