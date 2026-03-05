---
name: resend-cli
description: Use when working with the Resend CLI to script or automate Resend workflows—routes to sub-skills for CLI architecture and every major command.
license: MIT
metadata:
  author: shubhdeep
  homepage: https://github.com/Shubhdeep12/resend-cli
  source: https://github.com/Shubhdeep12/resend-cli-skills
inputs:
  - name: RESEND_API_KEY
    description: Resend API key used by the CLI. Obtain yours at https://resend.com/api-keys
    required: false

---

# Resend CLI Skills

## Overview

This skill collection documents how to use the `resend` CLI to interact with the Resend platform from scripts, CI, or AI agents.
Skills are organized by feature area and route to sub-skills describing the CLI’s architecture or individual top-level commands.

The underlying CLI repository:

- GitHub: https://github.com/Shubhdeep12/resend-cli

## Sub-Skills

Each sub-skill covers a specific CLI area. Use the table below to find the right skill:

| Area | Skill | Use When |
|------|-------|----------|
| **Core architecture & patterns** | `resend-cli-core` | Understand the CLI’s structure (`src/app.ts`), shared libraries, and UX/output conventions. |
| **Authentication & key management** | `resend-cli-command-auth` | Use for `resend auth` commands (login, key selection, environment precedence). |
| **Emails (send, list, retrieve)** | `resend-cli-command-emails` | Sending, listing, or retrieving emails with `resend emails`. |
| **Domains** | `resend-cli-command-domains` | Managing domains with `resend domains` (list, verify, DNS info). |
| **Contacts & properties** | `resend-cli-command-contacts` | Managing contacts with `resend contacts`. |
| **Contact fields** | `resend-cli-command-contact-properties` | Managing contact property definitions and metadata. |
| **Segments** | `resend-cli-command-segments` | Working with audience segments via `resend segments`. |
| **Topics** | `resend-cli-command-topics` | Managing subscription topics for opt-in/opt-out. |
| **Broadcasts** | `resend-cli-command-broadcasts` | Working with broadcasts and related metrics. |
| **Global metrics** | `resend-cli-command-metrics` | Viewing overall metrics and analytics. |
| **Broadcast metrics** | `resend-cli-command-metrics-broadcasts` | Viewing metrics for individual broadcasts. |
| **Templates** | `resend-cli-command-templates` | Managing templates (create, list, update, delete) via the CLI. |
| **Webhooks** | `resend-cli-command-webhooks` | Managing webhooks and deliveries. |
| **API keys** | `resend-cli-command-keys` | Managing API keys with `resend keys`. |
| **Upgrade CLI** | `resend-cli-command-upgrade` | Using `resend upgrade` to install or update the CLI binary. |

## Quick Routing

- **Need the CLI’s overall structure or to add a command?** Use `resend-cli-core`.
- **Modifying a top-level command (e.g., `emails`, `domains`, or `webhooks`)?** Use the corresponding `resend-cli-command-*` sub-skill.
- **Working with authentication or API key lookup?** Refer to `resend-cli-command-auth`.
- **Working on broadcasts, segments, topics, or templates?** Use their dedicated `resend-cli-command-*` skills for consistency.

## Common Setup

### Install the CLI

To install, follow the CLI docs or run:

- `npm install -g @shubhdeep12/resend-cli`
- Or use install scripts from https://github.com/Shubhdeep12/resend-cli

Verify installation:

```bash
resend --version
```

### Configure Authentication

Credentials are resolved in this order:

1. **`RESEND_API_KEY`** environment variable (or `.env` file in the working directory)
2. **Saved key via `resend auth login`** (only if `RESEND_API_KEY` is unset)

For consistent automation, set `RESEND_API_KEY` explicitly:

```bash
export RESEND_API_KEY="re_xxx"
resend emails list --json
```

## Resources

- [Resend CLI repository](https://github.com/Shubhdeep12/resend-cli)
- [Resend Docs](https://resend.com/docs)
- [Resend API Reference](https://resend.com/docs/api-reference)

