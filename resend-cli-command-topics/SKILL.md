---
name: resend-cli-command-topics
description: Describe and standardize the Resend CLI topics command behavior. Use when implementing, modifying, or documenting topic management via CLI.
---

# Resend CLI – `topics` Command

## Purpose

This skill documents how the `resend topics` command manages subscription topics: listing them, inspecting details, creating, updating, and removing topics. Use it whenever you edit `src/commands/topics.ts` or topic-related UX.

## Files and route map

- Main implementation: `src/commands/topics.ts`.
- Registered as the `topics` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` section **“resend topics”**.

## Subcommands and responsibilities

- **`topics list`**
  - List all topics.
  - Flag: `--json`.
  - Behavior:
    - Call list API and show id, name, default subscription, and description.
- **`topics get`**
  - Get a topic by ID.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call get API and display full topic details.
- **`topics create`**
  - Create a topic.
  - Flags:
    - `--name` / `-n`: topic name (required).
    - `--default-subscription` / `-d`: `opt_in` or `opt_out` (required).
    - `--description`: optional description.
    - `--json`.
  - Behavior:
    - Validate `--default-subscription` against allowed values.
    - Call create API and show new topic ID and configuration.
- **`topics update`**
  - Update a topic’s name and/or description.
  - Positional: `<id>`.
  - Flags:
    - `--name` / `-n`, `--description`.
    - `--json`.
  - Behavior:
    - Require at least one of `--name` or `--description`.
    - Update only provided fields.
- **`topics remove`**
  - Remove a topic.
  - Positional: `<id>`.
  - Flag: `--json`.
  - Behavior:
    - Call remove API and confirm deletion.

## UX and validation guidelines

- Be explicit when default-subscription values are invalid and show allowed values.
- Keep JSON responses single-payload and consistent across all subcommands.

## When to use this skill

Use this skill when:

- Modifying or extending the `resend topics` command.
- Changing how topics are created, listed, or updated via CLI.

