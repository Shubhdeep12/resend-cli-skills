# Resend CLI Skills

A set of Agent Skills for AI coding agents to help script, automate, and understand workflows using the [Resend CLI](https://github.com/Shubhdeep12/resend-cli). These skills adhere to the Agent Skills format and route you to specific knowledge about customizing and using the CLI.

## Available Skills

### [`resend-cli-core`](./resend-cli-core)
Describes the overall architecture and conventions of the Resend CLI. Use this when working with the CLI’s structure, adding or modifying top-level commands, shared libraries, or global output/UX.

### Command-Specific Skills

Each of these sub-skills documents a major `resend` command area, its subcommands, flags, and UX rules:

- [`resend-cli-command-auth`](./resend-cli-command-auth) – `resend auth` for login/key selection and API key resolution and precedence with `RESEND_API_KEY`.
- [`resend-cli-command-emails`](./resend-cli-command-emails) – `resend emails` for sending, listing, retrieving, updating, cancelling, batching, and receiving emails and attachments.
- [`resend-cli-command-domains`](./resend-cli-command-domains) – `resend domains` for managing sending domains and DNS verification.
- [`resend-cli-command-contacts`](./resend-cli-command-contacts) – `resend contacts` for contact management.
- [`resend-cli-command-contact-properties`](./resend-cli-command-contact-properties) – `resend contact-properties` for managing contact property schemas/metadata.
- [`resend-cli-command-segments`](./resend-cli-command-segments) – `resend segments` for audience segmentation.
- [`resend-cli-command-topics`](./resend-cli-command-topics) – `resend topics` for subscription/opt-in topics.
- [`resend-cli-command-broadcasts`](./resend-cli-command-broadcasts) – `resend broadcasts` for broadcast creation and analytics.
- [`resend-cli-command-metrics`](./resend-cli-command-metrics) – `resend metrics` for overall analytics and data.
- [`resend-cli-command-metrics-broadcasts`](./resend-cli-command-metrics-broadcasts) – `resend metrics broadcasts` for broadcast-specific analytics.
- [`resend-cli-command-templates`](./resend-cli-command-templates) – `resend templates` for managing templates (create, list, update, delete).
- [`resend-cli-command-webhooks`](./resend-cli-command-webhooks) – `resend webhooks` for managing webhooks and deliveries.
- [`resend-cli-command-keys`](./resend-cli-command-keys) – `resend keys` for API key management.
- [`resend-cli-command-upgrade`](./resend-cli-command-upgrade) – `resend upgrade` for installing or updating the CLI.

## Installation

After this repo is published, add all skills to your agent environment with:

```bash
npx skills add Shubhdeep12/resend-cli-skills
```

(If you fork or rename, adjust the identifier accordingly.)

## Usage

Skills are auto-invoked when your agent detects tasks involving the Resend CLI. Example prompts:

- "Explain how `resend emails send` works and which flags to use."
- "Add a `resend broadcasts list` subcommand that matches existing CLI conventions."
- "Improve DNS guidance output in `resend domains`."
- "Integrate a new endpoint into the `resend metrics` command following current UX patterns."

## Prerequisites

- [Resend CLI](https://github.com/Shubhdeep12/resend-cli) installed (`npm install -g @shubhdeep12/resend-cli` or as a standalone binary).
- A Resend account with a verified sending domain.
- API key set as the `RESEND_API_KEY` environment variable, or configured with `resend auth login`.

Get your API key at [https://resend.com/api-keys](https://resend.com/api-keys).

## License

MIT
