# Azure/Unreal-Pixel-Streaming

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Unreal-Pixel-Streaming
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:00:43+00:00

## Project purpose

UPDATE: There was an Azure Marketplace solution for Unreal Engine Pixel Streaming, which simplifies the deployment process and adds things like lifecycle management, a custom metrics dashboard and more: https://azuremarketplace.microsoft.com/marketplace/apps/epicgames.unreal-pixel-streaming?tab=Overview; however, this solution has been taken down from the Marketplace and Epic Games has open sourced it here: https://github.com/ue4plugins/UnrealPixelStreamingOnAzure

## Why this project is used

UPDATE: There was an Azure Marketplace solution for Unreal Engine Pixel Streaming, which simplifies the deployment process and adds things like lifecycle management, a custom metrics dashboard and more: https://azuremarketplace.microsoft.com/marketplace/apps/epicgames.unreal-pixel-streaming?tab=Overview; however, this solution has been taken down from the Marketplace and Epic Games has open sourced it here: https://github.com/ue4plugins/UnrealPixelStreamingOnAzure

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, PowerShell, HCL, PLSQL, HTML, CSS, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @azure/arm-compute, @azure/logger, @azure/ms-rest-nodeauth, applicationinsights, bcryptjs, cors, express, express-session, helmet, passport, passport-local, socket.io, ws, y18n, yargs
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Engine/Source/Programs/PixelStreaming/WebServers/SignallingWebServer/modules/authentication/db/index.js, Engine/Source/Programs/PixelStreaming/WebServers/SignallingWebServer/modules/authentication/index.js, Engine/Source/Programs/PixelStreaming/WebServers/SignallingWebServer/scripts/app.js, Engine/Source/Programs/PixelStreaming/WebServers/Matchmaker/matchmaker.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Unreal-Pixel-Streaming/blob/main/README.md
- README SHA: c8314380bb8115da5b72d85b7ab71bc99c696123
- Manifests: Engine/Source/Programs/PixelStreaming/WebServers/Matchmaker/package.json, Engine/Source/Programs/PixelStreaming/WebServers/SignallingWebServer/package.json
- Sampled source files: Engine/Source/Programs/PixelStreaming/WebServers/SignallingWebServer/modules/authentication/db/index.js, Engine/Source/Programs/PixelStreaming/WebServers/SignallingWebServer/modules/authentication/index.js, Engine/Source/Programs/PixelStreaming/WebServers/SignallingWebServer/scripts/app.js, Engine/Source/Programs/PixelStreaming/WebServers/Matchmaker/matchmaker.js
- Git tree state: captured
- Evidence fingerprint: 7ecc6994131e73074f33714a5731862523a9f6bc80a2af26a4acd51620dc0316

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
