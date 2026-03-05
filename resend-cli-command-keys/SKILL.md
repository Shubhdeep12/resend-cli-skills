---
name: resend-cli-command-keys
description: Describe and standardize the Resend CLI keys command behavior. Use when implementing, modifying, or documenting API key management via CLI.
---

# Resend CLI – `keys` Command

## Purpose

This skill documents how the `resend keys` command manages API keys from the Resend account: listing them and deleting them. Use it whenever you edit `src/commands/api-keys.ts` or key management UX.

## Files and route map

- Main implementation: `src/commands/api-keys.ts`.
- Registered as the `keys` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` section **“resend keys”**.

## Subcommands and responsibilities

- **`keys list`**
  - List all API keys with pagination.
  - Flags:
    - `--limit`, `--after`, `--before` for pagination.
    - `--json` for machine-readable output.
  - Behavior:
    - Enforce the standard list invariant (only one of `--after` or `--before`).
    - Call `resend.apiKeys.list(options)` (wrapper resides in `src/lib/api.ts`).
    - Human output: table with key metadata (id, name/label, created time, maybe last used) but never full secrets.
- **`keys delete`**
  - Delete an API key by ID.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call `resend.apiKeys.remove(id)` (or equivalent) and confirm removal.

## UX and safety guidelines

- Never print full API key values.
- Prefer clear messages such as:
  - “Deleted key `<id>`.”
  - Or explicit error when attempting to delete a non-existent key.
- Use `--json` for automation; emit a single structured payload (e.g. `{ "deleted": true, "id": "key_xxx" }`).

## When to use this skill

Use this skill when:

- Modifying or extending the `resend keys` command.
- Changing how API keys are listed, filtered, or removed in the CLI.

