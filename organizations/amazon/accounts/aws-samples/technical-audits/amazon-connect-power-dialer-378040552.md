# aws-samples/amazon-connect-power-dialer

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-power-dialer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:32:36+00:00

## Project purpose

04/21/24: Simplified dialing mechanism based on a single Step Function. Added attribute handling from Pinpoint list. Added ClientToken on start_outbound_voice_call to remove potential duplicate calls per campaign.

## Why this project is used

Serverless Dialer for Amazon Connect.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: pytz
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: PowerDialer-connectStatus/lambda_function.py, PowerDialer-dial/lambda_function.py, PowerDialer-getAvailAgents/lambda_function.py, PowerDialer-getConfig/lambda_function.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-power-dialer/blob/main/README.md
- README SHA: d382409e1e98c31291d6443e42a258c5fd4e419d
- Manifests: PowerDialer-connectStatus/requirements.txt, PowerDialer-dial/requirements.txt, PowerDialer-getAvailAgents/requirements.txt, PowerDialer-getConfig/requirements.txt, PowerDialer-getContacts/requirements.txt, PowerDialer-layer/requirements.txt
- Sampled source files: PowerDialer-connectStatus/lambda_function.py, PowerDialer-dial/lambda_function.py, PowerDialer-getAvailAgents/lambda_function.py, PowerDialer-getConfig/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: 838e5eaa29f61fce2e38d2b93adf53577a101af4f2e2c1a0ae071219d5e76d4c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
