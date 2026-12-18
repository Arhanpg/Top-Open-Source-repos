---
repository: stablyai/orca
url: https://github.com/stablyai/orca
category: ai-agents-agentic-systems
subcategory: agent-platforms
discovery_date: 2026-12-18
audit_status: batch2_verified
audit_date: 2026-12-18
verification_scope: Current README, MIT LICENSE, private vulnerability policy, relay JWT verifier and push-auth admission control inspected
---

# stablyai/orca

**GitHub:** [https://github.com/stablyai/orca](https://github.com/stablyai/orca)  
**Category:** AI agents and agentic systems / agent platforms  
**Default branch:** `main`  
**Repository metadata at review:** 193,513 stars; 12,506 forks; latest push 2026-12-18; MIT licence.  
**Audit status:** New discovery; manual static review of the desktop/mobile agent workspace concept, selected cloud authentication code and security policy. No app, remote host, agent provider or messaging bot was run.

## Technology stack and project structure

- **Product:** Local-first development workspace for coding agents, remote workspaces and bots.
- **Agent integration:** README describes using the user's own Claude Code or Codex installation and moving between chat UI and terminal.
- **Integrations:** Slack, Linear and GitHub workflows; agent orchestration with worker workspaces; remote servers/SSH hosts; mobile companion app.
- **Code base:** TypeScript appears as a primary language in GitHub metadata; the repository contains distinct cloud apps, shared protocol packages, desktop/mobile code and integration tests.
- **License:** MIT. The root LICENSE is the standard MIT grant; security policy is in .github/SECURITY.md.

## Core features

- Run a coding agent in a terminal or chat interface and switch between them.
- Delegate larger tasks to a coordinator that starts workers in separate workspaces.
- Connect a remote Orca server, SSH host or cloud VM so work can continue when the local laptop is offline.
- Receive mobile notifications when an agent needs input.
- Ask bots from supported collaboration tools to perform tasks and return results for human review.

## Source-level review observations

- The relay token verifier uses jose JWT verification, restricts the algorithm to ES256, checks configured issuer and audience, and validates required claims including a fixed-purpose host-control token and a constrained relay-host identifier.
- The push authentication admission component caps active unauthenticated database lookups at four and queues at most 32 waiters; additional requests receive a null result. This is an explicit resource-admission control, not a substitute for complete request throttling at other layers.
- The security policy defines credential, privilege/IPC/RPC, untrusted-input and unauthenticated-service boundaries. It explicitly treats local agents and terminals as running with the local user's permissions.

## Why and how it is useful

Orca combines a local coding-agent workspace with remote execution and collaboration-channel entry points. It is relevant for engineering teams that want to use their existing agent subscriptions and machines while coordinating work from desktop, mobile and chat systems.

## Limitations and security considerations

- **Local user privilege:** Agents and terminals run with the local user's permissions by design. Do not treat an agent workspace as a sandbox unless the host execution environment separately provides isolation.
- **Remote pairing and credentials:** Protect pairing keys, agent-hook tokens, provider credentials, Git credentials, SSH hosts and mobile-device authorization. Follow the project's trust-boundary guidance.
- **External integrations:** Slack/Linear/GitHub message content and repository metadata must be treated as untrusted input; constrain tools and capabilities exposed to agents.
- **Scope of static review:** Only selected relay/push authentication files and the policy were inspected. The complete IPC, local RPC, browser and remote-host flows were not exhaustively reviewed.
- **No verified exploit:** The selected review did not establish an exploitable vulnerability.

## Evidence and review boundary

- [README](https://github.com/stablyai/orca/blob/main/README.md)
- [MIT LICENSE](https://github.com/stablyai/orca/blob/main/LICENSE)
- [Security policy and threat model](https://github.com/stablyai/orca/blob/main/.github/SECURITY.md)
- [Relay JWT verifier](https://github.com/stablyai/orca/blob/main/cloud/apps/relay/src/authentication/relay-token-verifier.ts)
- [Push authentication admission control](https://github.com/stablyai/orca/blob/main/cloud/apps/push/src/http/push-auth-admission.ts)

No local install, build, authentication integration test, desktop/mobile session, remote agent, cloud deployment, network scan or penetration test was performed.
