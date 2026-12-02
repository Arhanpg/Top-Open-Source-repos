---
repository: openclaw/openclaw
url: https://github.com/openclaw/openclaw
category: ai-agents-agentic-systems
subcategory: agent-platforms
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, root LICENSE and security/telemetry statements inspected
---

# openclaw/openclaw

**GitHub:** [https://github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)  
**Category:** AI agents and agentic systems / self-hosted agent platforms  
**Default branch:** `main`  
**Audit status:** Manual static review of the current Gateway architecture, installation requirements, package metadata and license. No local Gateway or messaging integration was configured.

## Technology stack

- **Runtime:** Node.js; package metadata identifies the project as an npm package named `openclaw`.
- **Architecture:** Local Gateway/control plane for sessions, tools, events and channel connections, with a Control UI, CLI and terminal interface.
- **Messaging integrations:** README names Discord, iMessage, Slack, Microsoft Teams, Telegram, WhatsApp and 20+ other channels.
- **Agent extensibility:** Model providers, tools, skills, plugins and companion applications/nodes.
- **Persistence:** Package metadata advertises SQLite and PostgreSQL database engines and multiple state/agent/workboard/logbook/report stores.
- **Client platforms:** Native apps for macOS, iOS, Android, Windows and Linux are referenced by the README.
- **License:** MIT.

## Core features

- Runs a personal assistant on the user's own computer or server and connects it to existing chat platforms.
- Provides a Gateway that centralizes sessions, tools, events and channel connections.
- Supports hosted and local model providers, with model harnesses configured as replaceable integrations.
- Includes a Control UI, CLI/TUI, skills and plugins, plus companion apps/nodes for voice, camera, screen and device-local actions.
- Can be configured as a private personal assistant or a shared multi-user Gateway.
- Includes update checking and telemetry behavior documented in the README, with configuration for disabling the startup update check.

## Why and how it is useful

OpenClaw is useful when a user wants an always-available, self-hosted assistant reachable from messaging channels they already use. It combines model-provider selection, channels, tools and device integrations around one Gateway rather than requiring a separate bot implementation for each messaging platform.

## Evidence and verification status

- [Upstream README](https://github.com/openclaw/openclaw/blob/main/README.md)
- [package.json](https://github.com/openclaw/openclaw/blob/main/package.json)
- [LICENSE](https://github.com/openclaw/openclaw/blob/main/LICENSE)
- Verified: gateway architecture, messaging channel list, app/platform list, database engine metadata, package name/version, Node version instructions and MIT license.
- **Runtime caveat:** README currently requires Node 24.16.0+ on the 24.x line or 26.1.0+ on the 26.x line for direct npm install; follow the exact installer/runtime guidance for the checked release.
- **Security caveat:** README warns inbound messages are untrusted and tool execution runs on the host for the main session unless sandboxing is configured. Review pairing, sandboxing and Gateway exposure guidance before enabling channels for other users or exposing it remotely.
- **Privacy/telemetry caveat:** README states startup update checks are enabled by default and describes version/platform reporting and approximate-location derivation at the update service; anonymous feature statistics are opt-in. Configure the update-check setting if you want to stop the documented update telemetry.
- Not verified: channel authentication, model quality, host isolation, telemetry behavior in a deployed environment, or production security.
