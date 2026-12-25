# microsoft/AzureMonitorAddonForSplunk

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureMonitorAddonForSplunk
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:46:17+00:00

## Project purpose

This Splunk TA (add-on) is Open Source and not an officially support Microsoft product. Support is best effort. Members of the community (you) are encouraged to participate so that this popular TA can get the support its users richly deserve.

## Why this project is used

A Splunk add-on (aka modular input) that brings Metrics and Diagnostic Logs from various Azure ARM resources and the subscription-wide Activity Log (aka Audit Log) to Splunk Enterprise.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript, Shell, PowerShell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: adal-node, amqp10, async, bluebird, ms-rest-azure, request, request-promise, splunk-sdk, underscore
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bin/app/azure_activity_log.js, bin/app/azure_diagnostic_logs.js, bin/app/azure_monitor_logs.js, bin/app/checkpoints.js

## Setup and usage

- Installation and Configuration: This add-on requires an Azure Event Hub, Key Vault, Azure AD Service Principal and other configurations to properly integrate Splunk with Azure. Creating and configuring the Azure resources can be accomplished using one of the scripts available in the .\scripts folder as shown here:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AzureMonitorAddonForSplunk/blob/master/README.md
- README SHA: 50735930b67783784e3ae0241563dd8fe23357b3
- Manifests: bin/app/package.json
- Sampled source files: bin/app/azure_activity_log.js, bin/app/azure_diagnostic_logs.js, bin/app/azure_monitor_logs.js, bin/app/checkpoints.js
- Git tree state: captured
- Evidence fingerprint: c153a8625a068e9b13d7f411816acdbb1218078dc7577202d9371ecd7af8f334

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
