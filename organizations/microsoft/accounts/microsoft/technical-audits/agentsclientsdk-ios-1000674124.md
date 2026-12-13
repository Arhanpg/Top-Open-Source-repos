# microsoft/AgentsClientSDK.iOS

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AgentsClientSDK.iOS
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:56:58+00:00

## Project purpose

We make it easy for you to have multi modal interactions with the agents created through Microsoft Copilot Studio (MCS) and Agents SDK.

## Why this project is used

Agents ClientSDK iOS repository for Sample apps and releases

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

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/TextClientApp/TextClient/ContentView.swift, samples/TextClientApp/TextClient/TextClientApp.swift, samples/TextClientApp/TextClientTests/TextClientTests.swift, samples/TextClientApp/TextClientUITests/TextClientUITests.swift

## Setup and usage

- Getting started with iOS: This tutorial will help you connect with an agent created and published in Copilot Studio without authentication.
- Getting started with iOS: The SDK connects to agents using Directline protocol, which enables anonymous text based agent
- Getting started with iOS: interactions through websockets.
- Getting started with iOS: To ensure a smooth and successful integration of the SDK with your application, please make sure your development environment meets the following prerequisites.
- Usage: PluggableChatComponent(
- Usage: isPresented: $showChat,
- Usage: position: .bottomRight,
- Usage: customization: .default

## Limitations and caveats

- Known Limitations: - appsettings.json must be in the main bundle
- Known Limitations: - Speech services require additional Azure subscription keys
- Known Limitations: - Authentication requires proper Azure AD app registration
- Known Limitations: - Adaptive Cards require UIKit bridge for rendering in SwiftUI

## Evidence and provenance

- README: https://github.com/microsoft/AgentsClientSDK.iOS/blob/main/README.md
- README SHA: bda01a2f428c1b7a03d8b29a51e8bdd96bb8fbbc
- Manifests: none
- Sampled source files: samples/TextClientApp/TextClient/ContentView.swift, samples/TextClientApp/TextClient/TextClientApp.swift, samples/TextClientApp/TextClientTests/TextClientTests.swift, samples/TextClientApp/TextClientUITests/TextClientUITests.swift
- Git tree state: captured
- Evidence fingerprint: ab588c5c04e8c4468919cef0c8644ca281e1b586d1eec88711a814298fae84ca

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
