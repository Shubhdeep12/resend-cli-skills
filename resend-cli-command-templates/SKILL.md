---
name: resend-cli-command-templates
description: Describe and standardize the Resend CLI templates command behavior. Use when implementing, modifying, or documenting email template management via CLI.
---

# Resend CLI – `templates` Command

## Purpose

This skill explains how the `resend templates` command manages email templates (HTML-only, no React): listing, inspecting, opening, creating, updating, removing, duplicating, and publishing them.

## Files and route map

- Main implementation: `src/commands/templates.ts`.
- Registered as the `templates` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` section **“resend templates”**.

## Subcommands and responsibilities

- **`templates list`**
  - List templates with pagination.
  - Flags: `--limit`, `--after`, `--before`, `--json`.
- **`templates get`**
  - Get template by ID.
  - Positional: `<id>`.
  - Flag: `--json`.
- **`templates open`**
  - Print editor URL and optionally open in browser by ID or name.
  - Positional: `<id-or-name>`.
  - Flag: `--open` (default true).
- **`templates create`**
  - Create a new template.
  - Flags (see `docs/COMMANDS.md` for the full list):
    - Required: `--name` and either `--html` or `--html-file`.
    - Optional: `--subject`, `--text`, `--from`, `--alias`, `--reply-to`, `--variables`, `--json`.
  - Behavior:
    - Support HTML from inline string or file.
    - Validate required fields and JSON structures (`--variables`, any JSON-style reply-to forms).
- **`templates update`**
  - Update an existing template.
  - Positional: `<id>`.
  - Flags largely mirror `create`; only provided fields should be updated.
- **`templates remove`**
  - Remove a template by ID.
  - Positional: `<id>`.
  - Flag: `--json`.
- **`templates duplicate`**
  - Duplicate an existing template.
  - Positional: `<id>`.
  - Flag: `--json`.
- **`templates publish`**
  - Publish a template.
  - Positional: `<id>`.
  - Flag: `--json`.

## UX and validation guidelines

- For HTML content:
  - Prefer `--html-file` for longer templates; surface file IO errors clearly.
  - Ensure exactly one of `--html` or `--html-file` is provided when creating a new template.
- For JSON flags like `--variables`:
  - Validate shape and type; give an example when parsing fails.
- Keep `--json` output consistent, returning a single object per command.

## When to use this skill

Use this skill when:

- Modifying or extending the `resend templates` command.
- Changing how templates are created, edited, or published via CLI.

