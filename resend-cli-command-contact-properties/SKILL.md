---
name: resend-cli-command-contact-properties
description: Describe and standardize the Resend CLI contact-properties command behavior. Use when implementing, modifying, or documenting contact property management via CLI.
---

# Resend CLI – `contact-properties` Command

## Purpose

This skill documents how the `resend contact-properties` command manages contact properties: listing, inspecting, creating, updating, and removing them. Use it whenever you edit `src/commands/contact-properties.ts` or contact property UX.

## Files and route map

- Main implementation: `src/commands/contact-properties.ts`.
- Registered as the `contact-properties` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` section **“resend contact-properties”**.

## Subcommands and responsibilities

- **`contact-properties list`**
  - List contact properties with pagination.
  - Flags: `--limit`, `--after`, `--before`, `--json`.
  - Behavior:
    - Forbid `--after` and `--before` together.
    - Call the list API and render a table of properties (id, key, type, fallback).
- **`contact-properties get`**
  - Get contact property by ID.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call `get` API and display property metadata.
- **`contact-properties create`**
  - Create a contact property.
  - Flags:
    - `--key` / `-k`: property key (string).
    - `--type` / `-t`: `string` or `number`.
    - `--fallback-value`: default value when contact has no explicit value.
    - `--json`.
  - Behavior:
    - Require `--key` and `--type`.
    - Validate `--type` is one of the allowed values before calling the API.
    - Call create API with optional `fallbackValue`.
- **`contact-properties update`**
  - Update a property’s fallback value.
  - Positional: `<id>`.
  - Flags:
    - `--fallback-value`: new fallback (string or number).
    - `--json`.
  - Behavior:
    - Require `--fallback-value`.
    - Call update API with id and new fallback.
- **`contact-properties remove`**
  - Remove a property by ID.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call delete API and report success.

## UX and validation guidelines

- Surface type and allowed values clearly when `--type` is invalid.
- For list commands, keep pagination semantics consistent with other commands (`--limit`, `--after`, `--before`).
- Use `--json` for deterministic agent consumption; do not mix human-readable messages into JSON output.

## When to use this skill

Use this skill when:

- Modifying or extending the `resend contact-properties` command.
- Adjusting how properties are typed, defaulted, or displayed in the CLI.

