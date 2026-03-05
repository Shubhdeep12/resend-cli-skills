---
name: resend-cli-command-broadcasts
description: Describe and standardize the Resend CLI broadcasts command behavior. Use when implementing, modifying, or documenting marketing broadcast-related CLI subcommands or flags.
---

# Resend CLI – `broadcasts` Command

## Purpose

This skill documents how the `resend broadcasts` command manages marketing broadcasts: listing, inspecting, creating, sending, updating, removing, and opening them in the dashboard. Use it whenever you change `src/commands/broadcasts.ts` or broadcast UX.

## Files and route map

- Main implementation: `src/commands/broadcasts.ts`.
- Registered as the `broadcasts` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` section **“resend broadcasts”**.

## Subcommands and responsibilities

- **`broadcasts list`**
  - List broadcasts with pagination.
  - Flags: `--limit`, `--after`, `--before`, `--json`.
  - Behavior:
    - Forbid `--after` and `--before` together.
    - Call `resend.broadcasts.list(listOptions)` and render a table of basic info.
- **`broadcasts get`**
  - Get broadcast details by ID.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call `resend.broadcasts.get(id)` and show key metadata and status.
- **`broadcasts open`**
  - Print the editor URL for a broadcast (by ID or name) and optionally open it in the browser.
  - Positional: `<id-or-name>`.
  - Flag: `--open` (default true).
  - Behavior:
    - Resolve the broadcast by ID or name.
    - Log the editor URL, and when `--open` is true, attempt to open the URL using the platform’s default browser.
- **`broadcasts create`**
  - Create a broadcast, optionally sending it immediately or scheduling it.
  - Flags include (see `docs/COMMANDS.md` for the full list):
    - `--name`, `--segment-id`, `--from`, `--subject`.
    - Content from string or file: `--html`, `--text`, `--html-file`.
    - Other metadata: `--reply-to`, `--preview-text`, `--topic-id`.
    - Execution: `--send` (send now vs create draft), `--scheduled-at`.
    - `--json`.
  - Behavior:
    - Validate that the required content and targeting flags are provided.
    - Support HTML from either inline string or file.
    - When `--send` is passed, send immediately or at `--scheduled-at`; otherwise, create a draft.
- **`broadcasts send`**
  - Send a draft broadcast.
  - Positional: `<id>`.
  - Flags: `--scheduled-at`, `--json`.
  - Behavior:
    - Call the appropriate send/schedule API for an existing broadcast.
- **`broadcasts update`**
  - Update a draft broadcast’s metadata and content.
  - Positional: `<id>`.
  - Flags largely mirror `create` (name, segment, from, subject, html/html-file/text, reply-to, preview-text, topic-id, `--json`).
  - Behavior:
    - Only include fields that were supplied in the update payload.
    - Leave unspecified fields unchanged.
- **`broadcasts remove`**
  - Remove a broadcast.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call `resend.broadcasts.remove(id)` and reflect success or failure.

## UX and validation guidelines

- For content flags:
  - Make the combination rules clear (e.g. `--html` or `--html-file` required; avoid conflicting inputs).
  - When reading from `--html-file`, surface file read errors clearly and abort.
- For `--send` / `--scheduled-at`:
  - Treat immediate send vs scheduled send as mutually coherent:
    - `--send` with no `--scheduled-at` → send now.
    - `--send` with `--scheduled-at` → schedule send at specified time.
- Keep `--json` output clean and deterministic (no spinners, no extra text).

## When to use this skill

Use this skill when:

- Changing or extending the `resend broadcasts` command, its content flags, or scheduling behavior.
- Wiring new marketing/broadcast-related capabilities into the CLI.
- Adjusting UX around opening broadcasts in the dashboard.

