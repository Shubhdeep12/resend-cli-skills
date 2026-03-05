---
name: resend-cli-command-segments
description: Describe and standardize the Resend CLI segments command behavior. Use when implementing, modifying, or documenting segment management via CLI.
---

# Resend CLI – `segments` Command

## Purpose

This skill describes how the `resend segments` command manages audience segments: listing them, inspecting details, creating, and removing segments. Use it whenever you edit `src/commands/segments.ts` or segment UX.

## Files and route map

- Main implementation: `src/commands/segments.ts`.
- Registered as the `segments` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` section **“resend segments”**.

## Subcommands and responsibilities

- **`segments list`**
  - List segments with pagination.
  - Flags:
    - `--limit`, `--after`, `--before`.
    - `--json`.
  - Behavior:
    - Enforce the standard pagination rules (only one of `--after` or `--before`).
    - Call list API and render a table (id, name, created time, etc.).
- **`segments get`**
  - Get segment details by ID.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call get API and show key details (name, filters/conditions if exposed).
- **`segments create`**
  - Create a segment.
  - Flags:
    - `--name` / `-n`: required segment name.
    - `--json`.
  - Behavior:
    - Require `--name`.
    - Call create API and show new segment ID and name.
- **`segments remove`**
  - Remove a segment.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call remove API and confirm deletion.

## UX guidelines

- Keep list output compact and aligned with other list commands.
- Use `--json` for automation; ensure outputs are single JSON payloads without extra text.

## When to use this skill

Use this skill when:

- Modifying or extending the `resend segments` command.
- Changing how segments are created, listed, or removed via CLI.

