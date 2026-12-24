# microsoft/AzureFunctionforSplunkVS

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureFunctionforSplunkVS
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:28:19+00:00

## Project purpose

Due to lack of resources to maintain and changes in underlying dependencies, this repo is archived. It can still be forked.

## Why this project is used

An Azure Function to make Azure Monitor telemetry available to a Splunk monitoring system.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: AzureFunctionForSplunk/AzMonMessage.cs, AzureFunctionForSplunk/AzMonMessages.cs, AzureFunctionForSplunk/EhActivityLogsExt.cs, AzureFunctionForSplunk/EhDiagnosticLogsExt.cs

## Setup and usage

- Installation and Configuration: Installation and Configuration tasks for the overall solution fall into a few buckets:
- Installation and Configuration: * Diagnostics profiles

## Limitations and caveats

- Important Security Note: The HEC endpoint for a Splunk instance is SSL encrypted. This function CAN ignore the validity of the certificate. To do so, do not provide App Setting 'splunkCertThumbprint' or leave it blank. To ENABLE cert validation, make the value of that setting the thumbprint of the cert. If you provide the cert thumbprint, the splunkAddress must be https://

## Evidence and provenance

- README: https://github.com/microsoft/AzureFunctionforSplunkVS/blob/master/README.md
- README SHA: f53e37b182fad52107a8a0c084ba02650cd2a644
- Manifests: none
- Sampled source files: AzureFunctionForSplunk/AzMonMessage.cs, AzureFunctionForSplunk/AzMonMessages.cs, AzureFunctionForSplunk/EhActivityLogsExt.cs, AzureFunctionForSplunk/EhDiagnosticLogsExt.cs
- Git tree state: captured
- Evidence fingerprint: 109b4ec35413b92fd798ea7cc1fea515ba35a707893b1a37fbae32ee9b7fbb14

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
