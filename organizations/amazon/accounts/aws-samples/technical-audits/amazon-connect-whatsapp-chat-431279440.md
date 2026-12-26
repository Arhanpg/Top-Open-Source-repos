# aws-samples/amazon-connect-whatsapp-chat

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-whatsapp-chat
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:51:32+00:00

## Project purpose

This project contains source code and supporting files for supporting whatsapp chat direct integration using WhatsApp's Cloud API (using API V.14)or Twilio as message broker. Conversations can be escalated from chat to voice.

## Why this project is used

This project contains source code and supporting files for supporting whatsapp chat direct integration using WhatsApp's Cloud API (using API V.14)or Twilio as message broker. Conversations can be escalated from chat to voice.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, requests, twilio, urllib3
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: callback-dial/lambda_function.py, cloudapi-processExternal/lambda_function.py, getAvailableAgents/lambda_function.py, healthcheck/lambda_function.py

## Setup and usage

- Usage: 1. Initiate conversations from whatsapp using the designated number (for instance the sandbox defined one).
- Usage: 2. Messages will be converted to Amazon Connect chat messages and placed on the associated queue.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-whatsapp-chat/blob/main/README.md
- README SHA: c0f8d5334aeb08413bf3b9416d3bcb66055558ec
- Manifests: callback-dial/requirements.txt, cloudapi-processExternal/requirements.txt, dependencies/requirements.txt, getAvailableAgents/requirements.txt, healthcheck/requirements.txt, processConnectMessage/requirements.txt
- Sampled source files: callback-dial/lambda_function.py, cloudapi-processExternal/lambda_function.py, getAvailableAgents/lambda_function.py, healthcheck/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: 6b7a46eee6f88f00e86cccbd158967fde2d541fd3b432f368bc34a8252800161

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
