# Tencent/BrowserSkill

- Company: Tencent
- GitHub account: [Tencent](https://github.com/Tencent)
- Mapping status: verified
- Repository: [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill)
- Branch: main; repository ID: 1276665883
- Latest upstream revision inspected: 4258b9c49ec7f75063b3754e6d4e3339e478c861
- Licence: MIT
- Evidence state: manual static review completed
- Review scope: README, Rust/npm manifests, privacy and pairing documentation, MCP and selected auth/redaction source inspected. No builds or tests executed.

## Project overview

BrowserSkill connects AI agents to a user's existing Chrome, Edge or Firefox browser through a Rust CLI/daemon and TypeScript extension. It supports task-owned tabs, explicitly borrowed tabs, MCP and human take-over.

## Confirmed technical design

- Rust edition 2024 workspace, minimum Rust 1.89.0.
- TypeScript/JavaScript browser extension using Chromium DevTools Protocol and Firefox WebDriver BiDi.
- Local loopback WebSocket daemon; remote connection uses explicitly paired authenticated WSS.
- MCP adapter forwards calls over stdio to the local daemon.
- The extension itself does not call an AI provider.

## Trust and privacy observations

Task-owned and explicitly borrowed tabs can expose signed-in page content and session activity to the selected agent. Local pairing is optional, and unpaired local use has documented peer-impersonation risk. Remote pairing establishes the trust relationship with the selected server.

Optional debugging redacts recognized credential fields but may retain arbitrary sensitive page content. Video frames are not automatically masked. MCP secure-value/keychain input is not implemented; avoid sending credentials in arguments that an MCP client may log.

## Evidence

- [README](https://github.com/Tencent/BrowserSkill/blob/main/README.md)
- [Privacy policy](https://github.com/Tencent/BrowserSkill/blob/main/apps/extension/PRIVACY.md)
- [Local pairing](https://github.com/Tencent/BrowserSkill/blob/main/docs/local-pairing.md)
- [MCP](https://github.com/Tencent/BrowserSkill/blob/main/docs/mcp.md)
- [Licence](https://github.com/Tencent/BrowserSkill/blob/main/LICENSE)

This is a static evidence review, not a complete source-code or security audit.
