# Tencent/BrowserSkill

- Company/account: Tencent / [Tencent](https://github.com/Tencent)
- Repository: https://github.com/Tencent/BrowserSkill
- Default branch: main; repository ID: 1276665883
- Licence: MIT
- Latest upstream revision inspected: 4258b9c49ec7f75063b3754e6d4e3339e478c861 (17 December 2026)
- Audit status: manual_reviewed
- Scope: README, Cargo/npm manifests, CLI/MCP source, local-auth handshake, privacy policy, pairing/remote docs, redaction implementation and test inventory.
- Confidence: high for documented data flow/auth design; medium for end-to-end security.

## Purpose and architecture

BrowserSkill connects an AI agent to a user's existing Chrome, Edge or Firefox profile through a native bsk CLI/daemon and browser extension. The Rust workspace supplies CLI/daemon and shared protocol; the TypeScript/JavaScript extension uses Chromium DevTools Protocol and Firefox WebDriver BiDi. Cargo declares Rust edition 2024 and minimum Rust 1.89.0. MCP is exposed over stdio and forwards tool calls to the daemon.

Local communication uses a loopback WebSocket daemon (default port 52800). Remote mode uses an explicitly selected endpoint over authenticated WSS. The extension does not independently call an AI provider.

## Capabilities

- Task-owned tabs and explicitly borrowed tabs with configurable confirmation.
- DOM/accessibility inspection, page text, click/type/form interaction and screenshots.
- Browser profiles and named browser instances.
- CLI skills, MCP, browser cooperation and human take-over.
- Optional website debugging, semantic/action recording and tab-scoped task video.
- Firefox Standard Extension Mode and separately user-confirmed Enhanced Mode.

## Security and privacy

**Browser authority.** The privacy policy scopes page access to task-created or explicitly borrowed tabs. Once a task owns a tab, the agent may read page content and perform actions using the user's existing browser login/session. Treat a paired remote server as privileged to operate the connected browser profile.

**Local pairing.** Pairing is optional for local connections. An unpaired localhost connection does not prove peer identity; the project's local-pairing guide explicitly documents a local peer-impersonation risk. Pairing adds mutual challenge/proof authentication, and a failed verification does not silently downgrade an existing pairing. This is a documented local trust trade-off, not proof of remote exploitability.

**Remote trust.** Remote mode requires explicit pairing and authenticated WSS, except loopback development. Built-in daemon code supports credential hashes, rotation, expiration and revocation. Third-party gateway operators must implement equivalent authorization and device-routing isolation.

**Sensitive data.** The extension can access page DOM/text, screenshots, form state and (when requested) network headers/bodies, console output and tab video. Debugging redacts recognized credentials and common secret fields, but arbitrary page text, responses and console messages can still contain sensitive information. Video records pixels and does not automatically apply debugging redaction. Incognito does not prevent requested data collection or transmission under the selected endpoint's policy.

**MCP credentials.** The MCP guide says secure-value/keychain input is not implemented and warns against passing credentials in tool arguments where clients may log them.

Documented retention includes debugging records expiring after 30 days with bounded count/size and videos expiring after 24 hours with per-recording/aggregate caps. Exported copies and content already received by an agent/gateway are not removed by local expiry.

## Compatibility and maintenance

README lists macOS, Linux and Windows CLI/daemon support and Chrome/Edge Chromium 125+ and Firefox 153+ extension support. The repository is active and had a commit on 17 December 2026. The tree includes unit, browser and integration tests for cooperation, auth, redaction, debugging, browser control and daemon operation; their presence does not establish passing results.

## Review boundary

README, manifests, privacy and pairing docs, selected auth/transport/redaction source and test inventory were inspected. No Rust build, extension build, unit/browser/integration tests, penetration test or remote-gateway isolation test was run.

## Evidence

- [README](https://github.com/Tencent/BrowserSkill/blob/main/README.md)
- [Cargo workspace](https://github.com/Tencent/BrowserSkill/blob/main/Cargo.toml)
- [Privacy policy](https://github.com/Tencent/BrowserSkill/blob/main/apps/extension/PRIVACY.md)
- [Local pairing](https://github.com/Tencent/BrowserSkill/blob/main/docs/local-pairing.md)
- [Remote connection](https://github.com/Tencent/BrowserSkill/blob/main/docs/remote-extension-connection.md)
- [MCP guide](https://github.com/Tencent/BrowserSkill/blob/main/docs/mcp.md)
- [Local auth source](https://github.com/Tencent/BrowserSkill/blob/main/apps/extension/src/transport/local-auth.ts)
- [Daemon auth handshake](https://github.com/Tencent/BrowserSkill/blob/main/crates/bsk-cli/src/daemon/local_auth/handshake.rs)
- [Redaction implementation](https://github.com/Tencent/BrowserSkill/blob/main/apps/extension/src/debug/redact.ts)
- [Licence](https://github.com/Tencent/BrowserSkill/blob/main/LICENSE)

Static documentation, selected-source and test-inventory review only; not a full security assessment.
