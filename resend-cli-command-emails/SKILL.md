---
name: resend-cli-command-emails
description: Describe and standardize the Resend CLI emails command behavior and flags. Use when implementing, modifying, or documenting emails-related CLI subcommands or flags.
---

# Resend CLI – `emails` Command

## Purpose

This skill documents how the `resend emails` command is structured, which subcommands and flags it exposes, and how it interacts with the Resend Emails and Receiving APIs. Use it whenever you change `src/commands/emails.ts` or add new email-related behavior.

## Files and route map

- Main implementation: `src/commands/emails.ts`.
- Exported route map: `emailsRouteMap`.
- Registered as the `emails` top-level route in `src/app.ts`.

`emailsRouteMap` groups multiple subcommands:

- `send`
- `list`
- `get`
- `update`
- `cancel`
- `batch`
- `attachments` (sub-route with `list` and `get`)
- `receiving` (sub-route with:
  - `list`
  - `get`
  - `forward`
  - `attachments` (sub-route with `list` and `get`))

All of them use shared utilities:

- `ResendClient.getInstance()` from `src/lib/api.ts`.
- `stdout` from `src/lib/logger.ts`.
- `formatError`, `formatSuccess`, `formatTable` from `src/lib/output.ts`.
- `createSpinner` from `src/lib/ui.ts`.
- `parseString`, `parseLimit` from `src/lib/validators/index.ts`.

## `send` – sending a single email

### Key flags

- Content and recipients:
  - `--from` (alias `-f`): sender email.
  - `--to` (alias `-t`): recipient(s); supports a single address or comma-separated list.
  - `--subject` (alias `-s`): subject line (required when using `--html`/`--text`).
  - `--html`: HTML body.
  - `--text`: plain text body.
- Lists:
  - `--cc`: CC address(es); can be repeated or comma-separated.
  - `--bcc`: BCC address(es); can be repeated or comma-separated.
  - `--reply-to` / alias `-r`: reply-to addresses; repeated or comma-separated.
- Metadata:
  - `--tags`: JSON array of `{ "name": string, "value": string }`.
  - `--scheduled-at`: ISO 8601 schedule time.
  - `--topic-id`: subscription topic id.
  - `--headers`: JSON object of string key/value pairs.
  - `--idempotency-key`: optional idempotency key.
- Attachments:
  - `--attach`: repeatable file path flag; each file is read with `fs.readFile`.
- Templates:
  - `--template`: template ID.
  - `--template-variables`: JSON object of variables.
- Output:
  - `--json`: outputs JSON instead of human-formatted text and disables spinners.

### Validation rules

When updating this command, preserve these invariants:

- Require at least one of:
  - `--html` or `--text`, or
  - `--template`.
- Disallow mixing template and content:
  - If both content (`--html`/`--text`) and `--template` are provided, treat it as an error.
- When not using templates:
  - `--from` is required.
  - `--subject` is required when using `--html`/`--text`.
- `--to` is always required.
- Invalid JSON for `--tags`, `--headers`, or `--template-variables` must be handled with a clear error and early return.
- Attachments:
  - If reading a file fails, surface `Failed to read attachment <path>: <message>` and abort the send.

### Behavior

- Build a `CreateEmailOptions` payload based on whether a template is used.
- Call `resend.emails.send(payload, sendOptions)` where `sendOptions` may contain `idempotencyKey`.
- On success:
  - Human: show `Email sent! ID: <id>` with `formatSuccess`.
  - JSON: print `{ data }` as prettified JSON.

## `list` – listing sent emails

- Flags:
  - `--limit` / `-l`: integer 1–100.
  - `--after`: pagination cursor (email ID after which to list).
  - `--before`: pagination cursor (email ID before which to list).
  - `--json`: toggles JSON output.
- Rules:
  - Do not allow both `--after` and `--before` at once.
  - Use `parseLimit` for validation.
- Behavior:
  - Call `resend.emails.list(listOptions)` built from the flags.
  - On JSON output: print raw `data`.
  - On human output:
    - Render a table with columns `"ID"`, `"Subject"`, `"Last Event"`, `"Created At"`.
    - When `data.has_more` is true, append a dimmed hint about using `--after` or `--before` for pagination.

## `get` – get email details

- Positional:
  - `id`: email ID.
- Flags:
  - `--json`.
- Behavior:
  - Call `resend.emails.get(id)`.
  - On JSON: print raw data.
  - On human:
    - Log selected fields: `ID`, `Subject`, `From`, `To`, and `Last event`.

## `update` – reschedule a scheduled email

- Positional:
  - `id`: email ID.
- Flags:
  - `--scheduled-at` / alias `-s`: new schedule time (ISO 8601).
  - `--json`.
- Behavior:
  - Call `resend.emails.update({ id, scheduledAt })`.
  - On success: show `Email <id> rescheduled to <scheduledAt>` (and JSON if requested).

## `cancel` – cancel a scheduled email

- Positional:
  - `id`: email ID.
- Flags:
  - `--json`.
- Behavior:
  - Call `resend.emails.cancel(id)`.
  - On success: show `Email <id> cancelled`.

## `batch` – send multiple emails from JSON

- Flags:
  - `--file` / `-f`: path to a JSON file with an array of send payloads.
  - `--validation` / `-v`: `"strict"` (default) or `"permissive"`.
  - `--idempotency-key`: optional idempotency key for the batch.
  - `--json`.
- Input:
  - If `--file` is provided: read its contents.
  - Otherwise: read from `stdin`.
  - Expect a JSON array of `CreateEmailOptions`.
- Behavior:
  - Reject non-array JSON or empty arrays with a clear error.
  - Call `resend.batch.send(payload, { batchValidation, idempotencyKey? })`.
  - On success:
    - Human:
      - Show a summary `Batch sent: N emails`.
      - Render a table of `Index` and `Email ID`.
      - If partial errors exist in `data.errors`, show them as a warnings block.
    - JSON: print raw `data`.

## `attachments` – sent email attachments

### `attachments list`

- Positional:
  - `emailId`: sent email ID.
- Flags:
  - `--limit`, `--after`, `--before`, `--json`.
- Behavior:
  - Validate `--after` vs `--before` (only one).
  - Call `resend.emails.attachments.list({ emailId, ...paginationFlags })`.
  - Format results in a table: `ID`, `Filename`, `Size`, `Content-Type`, `Download URL`.

### `attachments get`

- Positional:
  - `emailId`, `attachmentId`.
- Flags:
  - `--json`.
- Behavior:
  - Call `resend.emails.attachments.get({ emailId, id: attachmentId })`.
  - Show attachment metadata (including download URL and expiry) in either JSON or human-readable form.

## `receiving` – inbound/received emails

### `receiving list`

- Flags:
  - `--limit`, `--after`, `--before`, `--json`.
- Behavior:
  - Same pagination rules as other list commands.
  - Call `resend.emails.receiving.list(opts)`.
  - Human output: table with `ID`, `Subject`, `From`, `Created`.

### `receiving get`

- Positional:
  - `id`: receiving email ID.
- Flags:
  - `--json`.
- Behavior:
  - Call `resend.emails.receiving.get(id)`.
  - Human output: show key fields (ID, subject, from, to, created, raw download URL if present).

### `receiving forward`

- Flags:
  - `--email-id`: ID of the received email to forward.
  - `--to`: recipient(s), comma-separated.
  - `--from`: sender address.
  - `--passthrough`: boolean; default true.
  - `--text`: custom text body (when passthrough false).
  - `--html`: custom HTML body (when passthrough false).
  - `--json`.
- Validation:
  - Require `--email-id`, `--to`, and `--from`.
  - When `--passthrough` is `false`, require `--text` and/or `--html`.
- Behavior:
  - Build options object for `resend.emails.receiving.forward`:
    - If passthrough is false, include `text`/`html`.
  - On success: show the new forwarded email ID.

### `receiving attachments` (list/get)

- Mirrors the structure of `attachments` for sent emails, but operates on `resend.emails.receiving.attachments.*`.
- Keep flags and UX consistent with the sent attachments commands.

## When to use this skill

Use this skill when:

- Changing or extending the `resend emails` command or any of its subcommands.
- Adding new flags or validation rules to email sending, listing, or receiving.
- Wiring new email-related capabilities from the Resend Emails or Receiving APIs into the CLI.

