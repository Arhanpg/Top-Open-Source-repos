# microsoft/AzureNetworkWatcherNSGFlowLogsConnector

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureNetworkWatcherNSGFlowLogsConnector
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:50:41+00:00

## Project purpose

This project installs into an Azure Function in your Azure subscription. Its job is to read NSG Flow Logs from your configured storage account, break the data into chunks that are the right size for your log analytics system to ingest, then transmit the chunks to that system. At present, you may choose from four output bindings: ArcSight, LogStash, Splunk HEC, Event Hub.

## Why this project is used

Ingest NSG flow logs and transmit to your log analytics system.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: NwNsgProject/BlobDetails.cs, NwNsgProject/BlobTriggerIngestAndTransmit.cs, NwNsgProject/Checkpoint.cs, NwNsgProject/classes.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AzureNetworkWatcherNSGFlowLogsConnector/blob/master/README.md
- README SHA: 7b9a18d8e903a6296a42845d086b9d7c28e71c1e
- Manifests: none
- Sampled source files: NwNsgProject/BlobDetails.cs, NwNsgProject/BlobTriggerIngestAndTransmit.cs, NwNsgProject/Checkpoint.cs, NwNsgProject/classes.cs
- Git tree state: captured
- Evidence fingerprint: d5405bfcfd921a7757c863e832af9c6a85c88a38308f1cd61703090fc25635dc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
