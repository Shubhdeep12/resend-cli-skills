---
name: resend-cli-command-webhooks
description: Describe and standardize the Resend CLI webhooks command behavior. Use when implementing, modifying, or documenting webhook-related CLI subcommands or flags.
---

# Resend CLI – `webhooks` Command

## Purpose

This skill explains how the `resend webhooks` command manages webhooks for email and contact/domain events: listing, inspecting, creating, updating, and deleting them. Use it whenever you change `src/commands/webhooks.ts` or webhook UX.

## Files and route map

- Main implementation: `src/commands/webhooks.ts`.
- Registered as the `webhooks` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` section **“resend webhooks”**.

## Supported event types

The CLI surfaces a fixed set of allowed webhook events (string union in code), including:

- Email lifecycle: `email.sent`, `email.scheduled`, `email.delivered`, `email.delivery_delayed`, `email.complained`, `email.bounced`, `email.opened`, `email.clicked`, `email.received`, `email.failed`, `email.suppressed`.
- Contacts: `contact.created`, `contact.updated`, `contact.deleted`.
- Domains: `domain.created`, `domain.updated`, `domain.deleted`.

`--events` is variadic; when omitted, the backend may treat it as “all events” depending on API defaults.

## Subcommands and behavior

- **`webhooks list`**
  - List webhooks, with pagination.
  - Flags: `--limit`, `--after`, `--before`, `--json`.
  - Behavior:
    - Forbid `--after` and `--before` at the same time.
    - Call `resend.webhooks.list(params)`.
    - Human output: table (`ID`, `Endpoint` (truncated), `Status`, `Created At`).
- **`webhooks get`**
  - Get webhook details by ID.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call `resend.webhooks.get(id)`.
    - Human output: show `ID`, `Endpoint`, `Status`, and list of `Events` or `"all"`.
- **`webhooks create`**
  - Create a new webhook.
  - Flags:
    - `--url` / `-u`: webhook endpoint URL.
    - `--endpoint`: same as `--url` (alias).
    - `--events` / `-e` (variadic): list of event types.
    - `--json`.
  - Behavior:
    - Require at least one of `--url` or `--endpoint`.
    - Build `CreateWebhookOptions` with `endpoint` and optional `events`.
    - Call `resend.webhooks.create(payload)` and show `Webhook created! ID: <id>`.
- **`webhooks update`**
  - Update an existing webhook’s endpoint, status, or events.
  - Positional: `<id>`.
  - Flags:
    - `--endpoint`: new URL.
    - `--status`: `"enabled"` or `"disabled"`.
    - `--events` / `-e` (variadic): event list.
    - `--json`.
  - Behavior:
    - Require at least one of `--endpoint`, `--status`, or `--events`.
    - Validate `--status` is `"enabled"` or `"disabled"`.
    - Build `UpdateWebhookOptions` containing only provided fields.
    - Call `resend.webhooks.update(id, payload)` and show “Webhook updated!”.
- **`webhooks delete`**
  - Delete a webhook.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call `resend.webhooks.remove(id)` and show “Webhook deleted!”.

## UX and validation guidelines

- Use `formatError` and `formatSuccess` for all user-facing error/success messages.
- Keep `--json` behavior consistent:
  - Disable spinners when `--json` is true.
  - Print raw response objects as prettified JSON.
- For `--events`:
  - Treat it as best-effort: validation of event names is primarily handled by the API; the CLI should surface backend error messages clearly.

## When to use this skill

Use this skill when:

- Changing or extending the `resend webhooks` command or flags.
- Wiring new webhook capabilities or event types into the CLI.
- Adjusting webhook UX, pagination, or output formats.

