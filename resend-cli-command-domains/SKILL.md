---
name: resend-cli-command-domains
description: Describe and standardize the Resend CLI domains command behavior. Use when implementing, modifying, or documenting domain-related CLI subcommands or flags.
---

# Resend CLI – `domains` Command

## Purpose

This skill explains how the `resend domains` command manages sending domains: listing, inspecting, creating, updating, removing, and verifying them. Use it whenever you touch `src/commands/domains.ts` or domain-related UX.

## Files and route map

- Main implementation: `src/commands/domains.ts`.
- Registered as the `domains` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` section **“resend domains”**.

## Subcommands and responsibilities

- **`domains list`**
  - List domains with optional pagination.
  - Flags: `--limit`, `--after`, `--before`, `--json`.
  - Behavior:
    - Do not allow `--after` and `--before` together.
    - Call `resend.domains.list(listOptions)`.
    - Human output: table with `ID`, `Name`, `Status`, `Region`.
- **`domains get`**
  - Get domain details by ID.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call `resend.domains.get(id)`.
    - Human output: key fields such as `ID`, `Name`, `Status`, `Region`, and whether DNS records exist.
- **`domains add`**
  - Create a new sending domain.
  - Positional: `<name>` (domain name).
  - Important flags:
    - `--region`: one of `us-east-1`, `eu-west-1`, `sa-east-1`, `ap-northeast-1`.
    - `--custom-return-path`: subdomain for return path.
    - `--capabilities`: JSON with `sending`/`receiving` fields.
    - `--open-tracking`, `--click-tracking`: booleans.
    - `--tls`: `"enforced"` or `"opportunistic"`.
    - `--json`.
  - Behavior:
    - Validate region and TLS against the allowed sets; fail fast on invalid values.
    - Parse `--capabilities` as JSON and surface clear errors if invalid.
    - Call `resend.domains.create(payload)` and show a success message with the new domain ID.
- **`domains update`**
  - Update toggles and capabilities for an existing domain.
  - Positional: `<id>`.
  - Flags mirror `domains add` where relevant:
    - `--click-tracking`, `--open-tracking`.
    - `--tls` (validated against allowed values).
    - `--capabilities` (JSON).
    - `--json`.
  - Behavior:
    - Build a partial update payload; omit fields that weren’t provided.
    - Call `resend.domains.update(payload)` and report success or error.
- **`domains remove`**
  - Remove a domain.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call `resend.domains.remove(id)` and report success.
- **`domains verify`**
  - Trigger verification for a domain.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call `resend.domains.verify(id)` and show a success message like “Domain verification triggered”.

## UX and validation guidelines

- Enforce valid values for `--region` and `--tls` with clear error messages.
- For JSON flags such as `--capabilities`, treat parsing failures as user errors and explain the expected shape.
- Keep output consistent with other commands:
  - Use `--json` for machine-readable responses.
  - Use `formatError`/`formatSuccess` and tables for human-friendly output.

## When to use this skill

Use this skill when:

- Changing or extending the `resend domains` command or its flags.
- Wiring new domain-related capabilities from the Resend Domains API into the CLI.
- Adjusting domain UX, validation, or output formats.

