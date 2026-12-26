# Azure/PSRule.Rules.Azure

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/PSRule.Rules.Azure
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:08:36+00:00

## Project purpose

A suite of rules to test Azure resources and Infrastructure as Code (IaC) using PSRule. The built-in rules test the configuration of Azure resources for security, reliability, and much more. Rules can be created to enforce your own policies and standards.

## Why this project is used

Rules to validate Azure resources and infrastructure as code (IaC) using PSRule.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell, C#, Bicep, HTML, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: pygments
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/PSRule.Rules.Azure.Benchmark/Program.cs, src/PSRule.Rules.Azure.Benchmark/PSRule.cs, src/PSRule.Rules.Azure.BuildTool/ClientBuilder.cs, src/PSRule.Rules.Azure.BuildTool/Models/AvailabilityZoneMapping.cs

## Setup and usage

- Getting started: PSRule for Azure provides two methods for analyzing Azure resources:
- Getting started: - _Pre-flight_ - Before resources are deployed from Azure Resource Manager templates.
- Getting started: - _In-flight_ - After resources are deployed to an Azure subscription.
- Getting started: For specific use cases see scenarios.
- Getting started: For additional details see the [FAQ][12].
- Getting started: To get started with a sample repository, see [PSRule for Azure Quick Start][13] on GitHub.
- Getting started: [12]: https://azure.github.io/PSRule.Rules.Azure/faq/
- Getting started: [13]: https://github.com/Azure/PSRule.Rules.Azure-quickstart

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/PSRule.Rules.Azure/blob/main/README.md
- README SHA: 6ef65a1537e64f178af49fb58f1b7d7cc9c81bce
- Manifests: packages/bicep-syntax/pyproject.toml
- Sampled source files: src/PSRule.Rules.Azure.Benchmark/Program.cs, src/PSRule.Rules.Azure.Benchmark/PSRule.cs, src/PSRule.Rules.Azure.BuildTool/ClientBuilder.cs, src/PSRule.Rules.Azure.BuildTool/Models/AvailabilityZoneMapping.cs
- Git tree state: captured
- Evidence fingerprint: e65e9eb4a1e3bb4209726f2f7b9652e1830cfeaa1f8a756bbb5acb71287bbc3b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
