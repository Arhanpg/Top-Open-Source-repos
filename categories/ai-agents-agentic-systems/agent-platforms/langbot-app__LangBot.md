---
repository: langbot-app/LangBot
url: https://github.com/langbot-app/LangBot
category: ai-agents-agentic-systems
subcategory: agent-platforms
discovery_date: 2026-12-18
audit_status: batch2_verified
audit_date: 2026-12-18
verification_scope: Current README, Apache-2.0 LICENSE, pyproject metadata, workspace role/permission implementation and HTTP authorization adapter inspected
---

# langbot-app/LangBot

**GitHub:** [https://github.com/langbot-app/LangBot](https://github.com/langbot-app/LangBot)  
**Category:** AI agents and agentic systems / chat-agent platform  
**Default branch:** `master`  
**Repository metadata at review:** 25,735 stars; 2,390 forks; latest push 2026-12-18; Apache-2.0 licence.  
**Audit status:** New discovery; manual static review of the platform README, Python project structure and workspace authorization code. No bot, provider, workspace or production deployment was started.

## Technology stack

- **Backend:** Python package/project with API, provider/model management, agent/runtime, platform adapters and integration tests.
- **Frontend:** Web application under the web directory, including React/TypeScript-oriented application and end-to-end tests.
- **Integrations:** README describes messaging platforms including Discord, Slack, LINE, Telegram, WeChat/WeCom, Feishu/Lark, DingTalk, QQ, WhatsApp and Matrix.
- **Agent ecosystem:** Provider/model connectors, tools, workflows, knowledge and plugin adapters are represented in the codebase.
- **License:** Apache-2.0, confirmed by root LICENSE.

## Core features

- Connects agent workflows to messaging platforms rather than requiring a separate bot implementation for each channel.
- Provides workspace-based organization and resource access.
- Includes model/provider selection, agent tools, plugin integrations and knowledge/workflow components.
- Offers user-facing workspace and platform administration through the web/API stack.

## Source-level review observations

- The role model defines owner, admin, developer, operator and viewer roles with explicit permission sets.
- Permission names include workspace/member/resource view and management, runtime operation, provider-secret management, API-key management, audit viewing and data export.
- The role permission map is exposed as an immutable mapping, and invalid role strings yield an empty permission set rather than inheriting a permissive default.
- The authorization layer checks effective workspace permissions and raises a permission-denied exception when a required permission is absent.
- The HTTP authorization module is a compatibility re-export of transport-neutral authorization primitives, suggesting that the same authorization logic can be shared across API adapters.
- The repository tree includes unit/integration tests for authorization hardening, installation authority, OAuth and related protected API surfaces; tests were not executed.

## Why and how it is useful

LangBot is useful for teams that want AI agents reachable through existing chat platforms and want workspace roles, providers, tools and workflow integrations in one self-hostable platform.

## Limitations and security considerations

- Treat inbound chat messages, uploaded files, provider outputs, webhooks and plugin/tool responses as untrusted input.
- Provider secrets and API keys should be managed through the platform's secret-management controls and kept out of prompts, logs and workspace exports.
- A permission matrix in source is positive evidence, but complete enforcement depends on every route, tool adapter and background operation consistently using the authorization context.
- No full endpoint-by-endpoint authorization review, provider OAuth flow test or multi-tenant isolation test was performed.
- No confirmed vulnerability was established by the selected static review.

## Evidence and review boundary

- [README](https://github.com/langbot-app/LangBot/blob/master/README.md)
- [Apache-2.0 LICENSE](https://github.com/langbot-app/LangBot/blob/master/LICENSE)
- [Python project metadata](https://github.com/langbot-app/LangBot/blob/master/pyproject.toml)
- [Workspace authorization model](https://github.com/langbot-app/LangBot/blob/master/src/langbot/pkg/api/authz.py)
- [HTTP authorization adapter](https://github.com/langbot-app/LangBot/blob/master/src/langbot/pkg/api/http/authz.py)
- [Authorization hardening tests](https://github.com/langbot-app/LangBot/tree/master/tests/unit_tests/api)

No installation, provider connection, chat-platform webhook, end-to-end bot flow, authorization test suite, build, performance run or security assessment was performed.
