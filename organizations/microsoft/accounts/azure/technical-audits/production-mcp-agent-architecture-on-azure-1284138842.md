# Azure/Production-MCP-Agent-Architecture-on-Azure

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Production-MCP-Agent-Architecture-on-Azure
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:13:23+00:00

## Project purpose

Bicep template for deploying a production-ready MCP (Model Context Protocol) server on Azure, following the reference architecture from *Building AI Agents on Azure with MCP*.

## Why this project is used

Bicep template for deploying a production-ready MCP (Model Context Protocol) server on Azure, following the reference architecture from Building AI Agents on Azure with MCP.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Bicep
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

No setup information established.

## Limitations and caveats

- Security notes: - The MCP server has no public IP or public ingress — APIM is the only external entry point
- Security notes: - All secrets are stored in Key Vault; the MCP server accesses them via Managed Identity at runtime
- Security notes: - APIM validates Entra ID JWT tokens before any request reaches the MCP server
- Security notes: - Rate limiting is enforced at APIM (100 requests/minute per client IP by default — adjust in the policy)
- Security notes: - Key Vault network ACLs deny all public access; only the MCP subnet has access
- Security notes: - Log Analytics retains 30 days of logs by default — increase retentionInDays for compliance requirements

## Evidence and provenance

- README: https://github.com/Azure/Production-MCP-Agent-Architecture-on-Azure/blob/main/README.md
- README SHA: 4974625723b7140ba8321d42ad0bc9a7fa3ef273
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 9e0fb283b962f216975da51dfefd2ce5b20a8b00cdefcbc9bf50b997cec4ce5b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
