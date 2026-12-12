# Azure/Azure-IoT-Security-Agent-CS

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Azure-IoT-Security-Agent-CS
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:14:09+00:00

## Project purpose

title="Azure Security Center for IoT" width="100" height="158">

## Why this project is used

Secure Azure IoT solutions end to end

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Shell, PowerShell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Agent/AgentAssemblySharedInfo.cs, src/Agent/Core/AgentBase.cs, src/Agent/Core/AgentTelemetry/Counter.cs, src/Agent/Core/AgentTelemetry/CounterType.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security Agent - C: ASC for IoT provides reference architecture for security agents that log, process, aggregate, and send security data through IoT hub.
- Security Agent - C: Security agents are designed to work in a constrained IoT environment, and are highly customizable in terms of values they provide when compared to the resources they consume.
- Security Agent - C: Security agents support the following IoT solution features:
- Security Agent - C: - Collect raw security events from the underlying OS (Linux, Windows). To learn more about available security data collectors, see ASC for IoT agent configuration.
- Security Agent - C: - Aggregate raw security events into messages sent through IoT hub.
- Security Agent - C: - Authenticate with existing device identity, or a dedicated module identity. See Security agent authentication methods to learn more.
- Security Agent - C: - Configure remotely through use of the atpforiot module twin. To learn more, see Configure an ASC for IoT agent.
- Security Agent - C: In this repository, you will find source code and binaries of C#-based security agents for Linux and Windows.

## Evidence and provenance

- README: https://github.com/Azure/Azure-IoT-Security-Agent-CS/blob/master/README.md
- README SHA: 9cd0a9c3200e2bd5991d50567423066ebc426101
- Manifests: none
- Sampled source files: src/Agent/AgentAssemblySharedInfo.cs, src/Agent/Core/AgentBase.cs, src/Agent/Core/AgentTelemetry/Counter.cs, src/Agent/Core/AgentTelemetry/CounterType.cs
- Git tree state: captured
- Evidence fingerprint: 93612bffbef6a9eee2bcd44478621009f797704fb398a468f97a89899b048a69

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
