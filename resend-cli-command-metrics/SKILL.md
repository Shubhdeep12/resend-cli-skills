---
name: resend-cli-command-metrics
description: Describe and standardize the Resend CLI metrics command behavior. Use when implementing, modifying, or documenting metrics dashboard subcommands via CLI.
---

# Resend CLI – `metrics` Command

## Purpose

This skill describes how the `resend metrics` command surfaces key metrics for emails, audience, and broadcasts. Use it whenever you edit `src/commands/metrics.ts` or metrics-related UX.

## Files and route map

- Main implementation: `src/commands/metrics.ts`.
- Registered as the `metrics` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` section **“resend metrics”**.

## Subcommands and responsibilities

- **`metrics emails`**
  - Show email metrics dashboard: totals + per-day graph (approximate UI view).
  - Flags:
    - `--days` / `-d`: time window in days (1–30, default 15).
    - `--json`: for scripts/agents.
  - Behavior:
    - Validate `--days` is within the allowed range before calling the API.
    - In human mode: render summary numbers and a simple per-day chart or table.
    - In JSON mode: return raw metrics suitable for programmatic consumption.
- **`metrics audience`**
  - Show audience metrics: new subscribed contacts per day.
  - Flags: same as `emails` (`--days`, `--json`).
  - Behavior:
    - Use identical validation and output patterns as `metrics emails`.
- **`metrics broadcasts`**
  - Show broadcast metrics: broadcasts sent per day.
  - Flags: `--days`, `--json`.
  - Behavior:
    - Same semantics as other metrics subcommands.
- **`metrics dashboard`**
  - Combined dashboard: emails, audience, and broadcasts metrics.
  - Flags:
    - `--days`, `--json`.
  - Behavior:
    - In JSON mode: return a single JSON payload containing all three metric sets.
    - In human mode: show 2–3 charts/tables (emails, audience, broadcasts) with clear headings.

## UX and validation guidelines

- Keep metrics output compact and legible in the terminal.
- Favor `--json` for agents and dashboards that parse the output.
- Apply consistent validation and error messages for the `--days` flag across all subcommands.

## When to use this skill

Use this skill when:

- Modifying or extending the `resend metrics` command.
- Changing how metrics windows, aggregations, or outputs are computed and presented.

