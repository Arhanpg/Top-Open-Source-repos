# amazon-connect/voicemail-express-amazon-connect

- Company: Amazon
- Account: amazon-connect
- Repository: https://github.com/amazon-connect/voicemail-express-amazon-connect
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T20:59:45+00:00

## Project purpose

> [!IMPORTANT] > **2025/11/05** - an issue has been identified in some regions that impacts how views are processed with dynamic code. If you are using the Guided Flow experience, and suddenly the media player bar is missing or greyed out, please follow the steps here to resolve. Once the corrected flow is added to the templates and validated, this message will be removed.

## Why this project is used

> [!IMPORTANT] > **2025/11/05** - an issue has been identified in some regions that impacts how views are processed with dynamic code. If you are using the Guided Flow experience, and suddenly the media player bar is missing or greyed out, please follow the steps here to resolve. Once the corrected flow is added to the templates and validated, this message will be removed.

## Core features

- **Security Enhancements**:: **Security Enhancements**:
  - Evidence: README.md#New Features
- Support for bucket versioning: Support for bucket versioning
  - Evidence: README.md#New Features
- Validated operation with customer-managed KMS keys. Documented setup changes.: Validated operation with customer-managed KMS keys. Documented setup changes.
  - Evidence: README.md#New Features
- **Performance Validation**:: **Performance Validation**:
  - Evidence: README.md#New Features
- Validated functionality for voicemails up to 25 minutes long, including generative summary: Validated functionality for voicemails up to 25 minutes long, including generative summary
  - Evidence: README.md#New Features
- Load tested voicemail capabilities up to 2000 voicemails per hour: Load tested voicemail capabilities up to 2000 voicemails per hour
  - Evidence: README.md#New Features
- **Example Flows**:: **Example Flows**:
  - Evidence: README.md#New Features
- Sample queue flow demonstrating how to cleanly do an uninterruptable voicemail while in a queue flow: Sample queue flow demonstrating how to cleanly do an uninterruptable voicemail while in a queue flow
  - Evidence: README.md#New Features
- Sample agent whisper flow which removes the voicemail flag when an agent is connected to a caller who was leaving a voicemail: Sample agent whisper flow which removes the voicemail flag when an agent is connected to a caller who was leaving a voicemail
  - Evidence: README.md#New Features
- **Documentation Updates**:: **Documentation Updates**:
  - Evidence: README.md#New Features
- Documented changes needed to support voicemail messages >5 minutes: Documented changes needed to support voicemail messages >5 minutes
  - Evidence: README.md#New Features
- Documented configuration allowing for voicemail self-service: Documented configuration allowing for voicemail self-service
  - Evidence: README.md#New Features
- Documented configuration for in-queue voicemails: Documented configuration for in-queue voicemails
  - Evidence: README.md#New Features
- **Fixes/Improvements:**: **Fixes/Improvements:**
  - Evidence: README.md#New Features
- Truncating voicemail transcripts longer than 2048 bytes ensure task compatability: Truncating voicemail transcripts longer than 2048 bytes ensure task compatability
  - Evidence: README.md#New Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Code/sub_build_data_payload.py, Code/sub_connect_guided_task.py, Code/sub_connect_task.py, Code/sub_genai_summary.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-connect/voicemail-express-amazon-connect/blob/main/README.md
- README SHA: d0860421f987fd1db3811cd477a55f4745759a4c
- Manifests: none
- Sampled source files: Code/sub_build_data_payload.py, Code/sub_connect_guided_task.py, Code/sub_connect_task.py, Code/sub_genai_summary.py
- Git tree state: captured
- Evidence fingerprint: f9e1c4d6e2f7a01f766014a16ef92cb5ffb871ab3ee2c6992de2f9a9f6b53247

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
