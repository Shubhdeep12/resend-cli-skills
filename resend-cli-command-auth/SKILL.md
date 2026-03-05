---
name: resend-cli-command-auth
description: Describe and standardize the Resend CLI auth command behavior. Use when implementing, modifying, or documenting CLI authentication flows (login, logout, whoami, list, select).
---

# Resend CLI – `auth` Command

## Purpose

This skill documents how the `resend auth` command manages local CLI authentication: saving API keys, selecting the active key, and inspecting current auth state.

## Files and route map

- Main implementation: `src/commands/auth.ts`.
- Registered as the `auth` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` section **“resend auth”** and its subcommands.

## Subcommands and behavior

- **`auth login`**
  - Purpose: Save/select an API key for CLI usage.
  - Typical usage: `resend auth login --key re_xxx --name my-key`.
  - Flags:
    - `--key` / `-k`: Resend API key (starts with `re_`).
    - `--name` / `-n`: Human-friendly key name.
  - Behavior:
    - Stores key in local CLI config (see config store in `src/lib/config`).
    - Optionally selects the saved key as active.
- **`auth logout`**
  - Purpose: Remove saved key(s) from local CLI config.
  - Flags:
    - `--name` / `-n`: remove a specific saved key.
    - `--all`: remove all saved keys.
  - Behavior:
    - When `--all` is passed, clears all saved keys.
    - When `--name` is used, removes only that entry.
- **`auth whoami`**
  - Purpose: Show current auth source and selected key.
  - Behavior:
    - Indicates whether auth comes from `RESEND_API_KEY` env var or saved config.
    - Prints the selected key name (not the raw secret).
- **`auth list`**
  - Purpose: List saved API keys.
  - Behavior:
    - Outputs a table or JSON list of saved keys by name and metadata (never full secrets).
- **`auth select`**
  - Purpose: Select the active saved API key by name.
  - Positional argument: `<name>`.
  - Behavior:
    - Marks the specified key as active in local config; subsequent CLI calls use it when `RESEND_API_KEY` is not set.

## Design and UX considerations

When changing auth behavior:

- Never print full API keys; only show safe identifiers (names, shortened ids).
- Prefer clear, actionable messages on success (e.g. “Saved key ‘staging’ and set as active”) and on error (e.g. “No saved key named ‘staging’”).
- Keep the behavior consistent with the `docs/AGENTS.md` recommended pattern:
  - `export RESEND_API_KEY="re_xxx"` for env-based auth.
  - Or `resend auth login` / `resend auth select` for persisted auth.

## When to use this skill

Use this skill when:

- Modifying the `resend auth` command or its subcommands.
- Changing how API keys are stored, selected, or surfaced to the user.
- Updating authentication-related documentation or UX in the CLI.

