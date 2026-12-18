---
repository: NousResearch/hermes-agent
url: https://github.com/NousResearch/hermes-agent
category: ai-agents-agentic-systems
subcategory: agent-platforms
discovery_date: 2026-12-18
audit_status: batch2_verified
audit_date: 2026-12-18
verification_scope: Current README, MIT LICENSE, SECURITY.md, pyproject and authentication/relay modules inspected
---

# NousResearch/hermes-agent

**GitHub:** [https://github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)  
**Category:** AI agents and agentic systems / personal multi-channel agent platforms  
**Default branch:** `main`  
**Repository metadata at review:** 274,101 stars; MIT source licence; latest push 2026-12-18.  
**Audit status:** New discovery; manual static review of the agent product, trust model, package pins and credential handling. No personal gateway or tool environment was run.

## Technology stack

- Python agent package and CLI/TUI, Python compatibility range >=3.11,<3.15 in the inspected pyproject.
- Multi-provider inference backends with explicit provider/OAuth flows.
- Messaging integrations include Telegram, Discord, Slack, WhatsApp and terminal/desktop clients.
- Skills, MCP servers, cron/scheduled automations, memory/session search and parallel subagents.
- Terminal backends include local execution and alternate container/cloud/remote execution environments.

## Core features

- Personal agent that creates and updates skills from task experience.
- Persistent memory and search across past conversations.
- Multi-channel access through one gateway process.
- Scheduled automation, delegation and concurrent subagents.
- CLI/TUI, desktop client and provider switching.

## Source-level review observations

- SECURITY.md explicitly defines Hermes as a single-tenant personal agent and states that OS-level isolation is the only meaningful security boundary against an adversarial LLM.
- The default terminal backend runs commands directly on the host. A non-default terminal backend can confine shell/file operations to a container, remote host or cloud sandbox, but this does not confine every process in the main Python agent.
- The policy calls out code-execution subprocesses, MCP subprocesses, plugin loading, hook dispatch and skill loading as paths that may still execute with the agent process trust envelope unless a full-sandbox posture is used.
- The auth module documents a cross-process file lock and atomic 0600 writes for the provider credential store.
- The relay module uses HMAC-SHA256 for signed WebSocket upgrade tokens and a five-minute default upgrade-token lifetime.

## Security and licence considerations

- Treat inbound email, web pages, chat messages, skill content, MCP responses and tool output as attacker-controlled input.
- Choose the full OS-level sandbox posture when untrusted input can influence tool/code execution; terminal-only isolation is narrower than process-wide containment.
- Skills and plugins execute with the agent's granted privileges; review third-party skills and do not treat in-process scanners or approval gates as hard containment.
- MIT applies to the source code. The root licence specifically warns that redistributors must use their own Google Cloud OAuth client and must not reuse Nous Research's registered client credentials.
- No confirmed vulnerability was established by the selected static review.

## Evidence and review boundary

- [README](https://github.com/NousResearch/hermes-agent/blob/main/README.md)
- [MIT LICENSE and OAuth client notice](https://github.com/NousResearch/hermes-agent/blob/main/LICENSE)
- [Security policy and trust model](https://github.com/NousResearch/hermes-agent/blob/main/SECURITY.md)
- [Python project manifest](https://github.com/NousResearch/hermes-agent/blob/main/pyproject.toml)
- [Provider authentication store](https://github.com/NousResearch/hermes-agent/blob/main/hermes_cli/auth.py)
- [Gateway relay authentication](https://github.com/NousResearch/hermes-agent/blob/main/gateway/relay/auth.py)

No install, gateway start, agent run, OAuth login, terminal backend, container sandbox, plugin/MCP execution, scheduled task, security test or benchmark was performed.
