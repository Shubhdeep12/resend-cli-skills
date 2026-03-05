---
name: resend-cli-core
description: Describe the overall architecture and conventions of the Resend CLI. Use when adding or modifying commands, shared libraries, or cross-cutting behavior in the CLI.
---

# Resend CLI – Core Architecture

## Purpose

This skill explains how the Resend CLI is structured and how commands are wired together so agents can safely extend or modify it without guessing.

## Entry point and application wiring

- The CLI entrypoint is the `resend` application defined in `src/app.ts`.
- In `src/app.ts`:
  - Builds a root route map via `buildRouteMap({ routes, docs })`.
  - Registers one route per top-level command:
    - `auth`, `emails`, `metrics`, `domains`, `contacts`, `broadcasts`, `webhooks`, `keys`, `segments`, `topics`, `contact-properties`, `templates`, `upgrade`.
  - Uses `buildApplication(root, { name: "resend", versionInfo, scanner })` to create the CLI app.
- The root docs brief is:
  - `"CLI for Resend - Power your emails with code"`.

## Shared libraries (lib/)

When implementing or updating commands, prefer shared utilities under `src/lib/` rather than inlining logic in commands:

- `src/lib/api.ts`
  - Exposes `ResendClient.getInstance()` for authenticated API access.
  - All commands should use this instead of constructing their own Resend clients.
- `src/lib/logger.ts`
  - Exposes `stdout` for writing to standard output in a consistent way.
- `src/lib/output.ts`
  - Provides `formatError`, `formatSuccess`, `formatTable` and other helpers for user-facing messages and tables.
- `src/lib/ui.ts`
  - Provides `createSpinner({ enabled })` for CLI spinners; commands should use this for long-running operations and respect `--json` flags by disabling spinners when JSON output is requested.
- `src/lib/validators/index.ts`
  - Provides parsers such as `parseString`, `parseLimit`, etc., to be used with `@stricli/core` parameters.
- `src/lib/constants` and `src/lib/prompts.ts`
  - Hold various user-facing messages, environment constants, and prompt flows.

## Command structure and patterns

- Each command lives in `src/commands/<name>.ts` and exports a `*RouteMap`:
  - Example: `emailsRouteMap` in `src/commands/emails.ts`.
  - Example: `domainsRouteMap` in `src/commands/domains.ts`.
- Commands are built using `@stricli/core`:
  - `buildRouteMap({ routes, docs })` groups subcommands.
  - `buildCommand({ parameters, docs, func })` defines a leaf command.
- Common patterns:
  - **Flags**:
    - Declared under `parameters.flags` with `kind` (`"parsed"` or `"boolean"`), `parse` function, `brief`, and `optional` / `variadic`.
    - Short aliases are declared via `parameters.aliases` (e.g. `{ f: "from" }`).
  - **Positional arguments**:
    - Declared with `parameters.positional.kind === "tuple"` and `parameters` array of `{ parse, brief, placeholder }`.
  - **Docs**:
    - Each command and subcommand must have a concise `docs.brief` string describing what it does.

## Output and UX conventions

When modifying or adding commands, follow these UX rules:

- **Error handling**
  - Use `formatError("message")` and `stdout(formatError(...))` for user-visible errors.
  - Prefer early returns on validation failures (e.g. missing flags, invalid combinations).
- **Success messages**
  - Use `formatSuccess("message")` for clear, affirmative feedback (e.g. “Email sent! ID: …”).
- **Tables**
  - Use `formatTable(headers, rows)` for tabular output; keep columns small and readable, truncating very long strings where needed.
- **JSON output**
  - Most commands support a `--json` boolean flag:
    - When `--json` is true, disable spinners and human-oriented text.
    - Output raw data or `{ data, error }` as prettified JSON via `stdout(JSON.stringify(..., null, 2))`.
- **Spinners**
  - Wrap long-running tasks with `createSpinner({ enabled: !flags.json })`.
  - Use `s.start("Descriptive message...")` and `s.stop("Done message" or formatted error/success)`.

## Resend API usage

- All HTTP calls should go through the shared Resend client:
  - `const resend = ResendClient.getInstance();`
  - Then call the appropriate namespace: `resend.emails.send`, `resend.domains.list`, `resend.webhooks.create`, etc.
- Whenever you add a new capability:
  - Prefer reusing existing patterns for handling `{ data, error }` responses.
  - Ensure errors from the SDK are surfaced with `error.message` wrapped in `formatError`.

## When to use this skill

Use this skill when:

- Adding a **new top-level command** or subcommand and you need to follow the existing route/command patterns.
- Modifying **cross-cutting behavior**:
  - Application wiring in `src/app.ts`.
  - Shared libs in `src/lib/*`.
  - General UX or output conventions.
- Refactoring **multiple commands** in a way that affects shared patterns.

