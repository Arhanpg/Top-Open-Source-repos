# aws-samples/amazon-connect-chat-redaction

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-chat-redaction
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:07:15+00:00

## Project purpose

Amazon Connect is an omnichannel, cloud-based contact center service provided by AWS. Amazon Connect provides users with the ability to record chat conversations. When a chat conversation is recorded, the chat transcript is put into an S3 file. Oftentimes customers need to review transcripts to ensure that best practices are being followed and to understand the customer interactions. However, when customers review the transcripts, they typically should not see sensitive information in the transcript. Amazon Connect provides Contact Lens for contacts on the voice channel, which has the ability to remove such sensitive data, but Contact Lens is not currently available on the chat channel. This solution provides users with a way to remove sensitive data from their chat transcripts so that managers and supervisors can review past conversations without being exposed to any sensitive data.

## Why this project is used

Amazon Connect is an omnichannel, cloud-based contact center service provided by AWS. Amazon Connect provides users with the ability to record chat conversations. When a chat conversation is recorded, the chat transcript is put into an S3 file. Oftentimes customers need to review transcripts to ensure that best practices are being followed and to understand the customer interactions. However, when customers review the transcripts, they typically should not see sensitive information in the transcript. Amazon Connect provides Contact Lens for contacts on the voice channel, which has the ability to remove such sensitive data, but Contact Lens is not currently available on the chat channel. This solution provides users with a way to remove sensitive data from their chat transcripts so that managers and supervisors can review past conversations without being exposed to any sensitive data.

## Core features

No separately supported feature list extracted.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: functions/checkComprehendJobStatus/checkComprehendJobStatus.py, functions/invokeRedactionStateMachine/invokeRedactionStateMachine.py, functions/loadTranscript/loadTranscript.py, functions/storeRedactedTranscript/storeRedactedTranscript.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-chat-redaction/blob/main/README.md
- README SHA: 777d3445d3cb9e29d5bbbd1b82f8352441b1c39c
- Manifests: none
- Sampled source files: functions/checkComprehendJobStatus/checkComprehendJobStatus.py, functions/invokeRedactionStateMachine/invokeRedactionStateMachine.py, functions/loadTranscript/loadTranscript.py, functions/storeRedactedTranscript/storeRedactedTranscript.py
- Git tree state: captured
- Evidence fingerprint: e384db9af1397e9e4757118b7c186cfbaecb8c49cc76f7a118456827de8f8bef

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
