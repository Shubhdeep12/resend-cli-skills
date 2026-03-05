---
name: resend-cli-command-upgrade
description: Describe and standardize the Resend CLI upgrade command behavior. Use when implementing, modifying, or documenting CLI upgrade checks and messaging.
---

# Resend CLI – `upgrade` Command

## Purpose

This skill documents how the `resend upgrade` command checks for new CLI versions and guides the user on how to upgrade. Use it whenever you edit `src/commands/upgrade.ts` or version-checking behavior.

## Files and route map

- Main implementation: `src/commands/upgrade.ts`.
- Registered as the `upgrade` top-level route in `src/app.ts`.
- Command-line reference: see the `docs/COMMANDS.md` section **“resend upgrade”**.

## Subcommands and behavior

- **`upgrade check`**
  - Check for a new CLI version and show upgrade instructions.
  - No flags beyond `--help`.
  - Behavior:
    - Compare the current CLI version with the latest published version (see `src/lib/version-check.ts` and `src/lib/package-identity.ts`).
    - If up-to-date:
      - Print a concise message confirming the user is on the latest version.
    - If out-of-date:
      - Show the latest version and recommended upgrade commands:
        - For npm users: `npm install -g @shubhdeep12/resend-cli`.
        - For binary users: link or instructions to download the latest release.

## UX guidelines

- Keep messages short and actionable; this command is informational, not data-heavy.
- Do not emit JSON; this command is targeted at humans, not automation.
- Avoid hard-coding version strings; always read from shared version/identity utilities so behavior stays in sync with releases.

## When to use this skill

Use this skill when:

- Modifying or extending the `resend upgrade` command.
- Changing how version checks or upgrade instructions are displayed.

