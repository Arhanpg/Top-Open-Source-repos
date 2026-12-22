# Azure/Connectors-NET-SDK

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Connectors-NET-SDK
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:53:11+00:00

## Project purpose

Type-safe .NET clients for Azure connectors — call Office 365, SharePoint, Teams, Dataverse, and 1,000+ connectors directly from Azure Functions and other .NET apps.

## Why this project is used

A rich .NET SDK providing runtime components for typed Azure connector clients.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Azure.Connectors.Sdk/ConnectorClientBase.cs, src/Azure.Connectors.Sdk/ConnectorClientOptions.cs, src/Azure.Connectors.Sdk/ConnectorConnectionOptions.cs, src/Azure.Connectors.Sdk/ConnectorConnectionResolver.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Known limitations: **Model Context Protocol (MCP):** Generated POST /mcp methods that return
- Known limitations: Task without a result discard the response body and do not expose or carry
- Known limitations: forward the Mcp-Session-Id header. An HTTP 200 can therefore appear successful
- Known limitations: even when the response contains a JSON-RPC error. Do not use these methods for
- Known limitations: operations that need a reply or a session, such as listing tools or reading tool
- Known limitations: results. Follow the MCP reply and session support issue for the fix.

## Evidence and provenance

- README: https://github.com/Azure/Connectors-NET-SDK/blob/main/README.md
- README SHA: c74a85fcb5de62dc6c279292d7eba430743de2e3
- Manifests: none
- Sampled source files: src/Azure.Connectors.Sdk/ConnectorClientBase.cs, src/Azure.Connectors.Sdk/ConnectorClientOptions.cs, src/Azure.Connectors.Sdk/ConnectorConnectionOptions.cs, src/Azure.Connectors.Sdk/ConnectorConnectionResolver.cs
- Git tree state: captured
- Evidence fingerprint: 39aac7f61139597f3a5bb63c1e60bde47aa80fd3737f7e37dc21db887ba7a873

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
