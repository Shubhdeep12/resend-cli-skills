---
name: resend-cli-command-contacts
description: Describe and standardize the Resend CLI contacts command behavior. Use when implementing, modifying, or documenting contact management, segment membership, or topic subscriptions via CLI.
---

# Resend CLI – `contacts` Command

## Purpose

This skill explains how the `resend contacts` command manages contacts themselves as well as their segment and topic relationships. Use it whenever you edit `src/commands/contacts.ts` or contact-related UX.

## Files and route map

- Main implementation: `src/commands/contacts.ts`.
- Registered as the `contacts` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` sections **“resend contacts”**, **“resend contacts segments”**, and **“resend contacts topics”**.

## Core contact subcommands

- **`contacts list`**
  - List contacts, optionally scoped to a segment.
  - Flags:
    - `--segment-id` / `-s`: limit to a specific segment.
    - Pagination: `--limit`, `--after`, `--before`.
    - `--json`.
  - Behavior:
    - Forbid `--after` and `--before` together.
    - Call `resend.contacts.list(options)` (exact API wrapper defined in `src/lib/api.ts`).
    - Human output: table of contacts with key fields (id, email, status).
- **`contacts get`**
  - Get a contact by ID or email.
  - Options:
    - `--id`, `--email`, or positional `<id-or-email>`.
    - `--json`.
  - Behavior:
    - Resolve ambiguity between flags and positional arguments with a clear precedence rule.
    - Call the appropriate get API and display or return details.
- **`contacts create`**
  - Create a new contact.
  - Required:
    - `--email` / `-e`.
  - Optional:
    - `--first-name` / `-f`, `--last-name` / `-l`.
    - `--unsubscribed` boolean.
    - `--properties`: JSON object of custom fields.
    - `--segments`: JSON array of segment IDs to join.
    - `--topics`: JSON array of `{ id, subscription }` objects.
    - `--json`.
  - Behavior:
    - Validate JSON flags and surface parsing errors clearly.
    - Attach segments/topics in the same call where API supports it.
- **`contacts update`**
  - Update a contact by ID or email.
  - Options:
    - Identify target via `--id`, `--email`, or `<id-or-email>`.
    - Fields identical or similar to `create` (names, unsubscribed flag, properties).
    - `--json`.
  - Behavior:
    - Only send fields that are provided; treat others as unchanged.
- **`contacts remove`**
  - Remove a contact.
  - Positional: `<id-or-email>`.
  - Flag: `--json`.
  - Behavior:
    - Call delete API and report success/failure.

## Segment membership subcommands (`contacts segments`)

- **`contacts segments add`**
  - Add a contact to a segment.
  - Identify contact by `--contact-id`, `--email`, or `<id-or-email>`.
  - Identify segment by `--segment-id` or positional `<segment-id>`.
  - Flag: `--json`.
- **`contacts segments list`**
  - List segments for a contact.
  - Identify contact as above.
  - Flags: `--limit`, `--after`, `--before`, `--json`.
- **`contacts segments remove`**
  - Remove a contact from a segment.
  - Identify contact and segment using the same flags/positionals as `add`.

All three should:

- Use consistent resolution rules between flags and positionals.
- Use pagination in the same style as other list commands.

## Topic subscription subcommands (`contacts topics`)

- **`contacts topics list`**
  - List topic subscriptions for a contact.
  - Identify contact by `--id`, `--email`, or `<id-or-email>`.
  - Flags: `--limit`, `--after`, `--before`, `--json`.
- **`contacts topics update`**
  - Update a contact’s topic subscriptions.
  - Identify contact via `--id`, `--email`, or `<id-or-email>`.
  - `--topics`: JSON array of `{ id, subscription }` objects.
  - Flag: `--json`.

Guidelines:

- Treat invalid topic JSON as user error with a clear example of the expected shape.
- Ensure `subscription` values match allowed strings (e.g. `opt_in`, `opt_out`), surfacing backend errors where necessary.

## UX and validation guidelines

- For all contact commands:
  - Prefer `--json` for agents and automation; keep JSON outputs single-payload and deterministic.
  - Use `formatError`/`formatSuccess` consistently; never mix extra text into JSON output.
- For list commands:
  - Enforce the pagination invariant (only one of `--after`/`--before`) and reuse `parseLimit`.

## When to use this skill

Use this skill when:

- Modifying or extending the `resend contacts` command, including segments or topics subcommands.
- Adjusting how contacts join/leave segments or change topic subscriptions.
- Changing validation rules or UX for contacts, segments, or topics in the CLI.

