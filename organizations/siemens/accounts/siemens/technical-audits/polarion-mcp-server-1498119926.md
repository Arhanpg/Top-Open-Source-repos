# siemens/polarion-mcp-server

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/polarion-mcp-server
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T10:56:04+00:00

## Project purpose

SPDX-FileCopyrightText: 2026 Siemens SPDX-License-Identifier: MIT -->

## Why this project is used

Official MCP server for Siemens Polarion ALM. Built into Polarion 2612 and later, it securely connects requirements, tests, LiveDocs, plans and traceability to Claude, ChatGPT, GitHub Copilot, Cursor, VS Code and other AI tools using personal access tokens.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Quick start: 1. **Enable the server (administrator).** Add both properties to polarion.properties and restart Polarion:
- Quick start: com.siemens.polarion.rest.enabled=true
- Quick start: com.siemens.polarion.mcp.enabled=true
- Quick start: 2. **Create a personal access token.** In Polarion, open your user menu and create a personal access token.
- Quick start: 3. **Connect your AI client** to https:// /polarion/mcp/ with the header Authorization: Bearer :
- Quick start: | Client | Command or configuration | Guide |
- Quick start: | VS Code (GitHub Copilot) | .vscode/mcp.json with a token prompt | VS Code |
- Quick start: | GitHub Copilot CLI | /mcp add, type HTTP | Copilot CLI |

## Limitations and caveats

- Security: * The server is **off by default**.
- Security: * Users connect with **their own personal access token** and see only what they may see.
- Security: * Data goes only to the AI client the user connected. Use an assistant your company has approved for engineering data.
- Security: * Never commit tokens to version control.
- Security: To report a vulnerability, see SECURITY.md.

## Evidence and provenance

- README: https://github.com/siemens/polarion-mcp-server/blob/main/README.md
- README SHA: 43cf1f63657be90fe55e43b40de9975a8ba31ad0
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 1f0c91cb747ca7f754057bb093a06f785dd5a1f602c582c3496ae2fe3cfa4d8e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
