# microsoft/Build-Mobile-App-with-Chat

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build-Mobile-App-with-Chat
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:26:01+00:00

## Project purpose

Summary =======

## Why this project is used

The tutorial uses several Azure services to power a real-time chat infrastructure that is readymade for analytics. Event Hubs ingest chat messages received from websites running in Web Apps. Web Jobs are used to pull chat messages from Event Hubs, invoke the Text Analytics API to apply sentiment scores to each message and to forward messages to Service Bus Topics from which chat participants receive their messages. Stream Analytics is used to drive the archival of scored chat messages into Document DB and Azure Search is used to make the stored chat messages full text searchable.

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

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build-Mobile-App-with-Chat/blob/master/Readme.md
- README SHA: 8b7522c3a3961413fb8b01645dabecb5f1146ccc
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 5f0cfdba079fc6e070527b87b59592ed0639f4dde7a9b66a362b17a5331616da

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
