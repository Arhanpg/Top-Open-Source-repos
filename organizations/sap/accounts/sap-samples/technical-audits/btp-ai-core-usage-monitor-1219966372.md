# SAP-samples/btp-ai-core-usage-monitor

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/btp-ai-core-usage-monitor
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:16:39+00:00

## Project purpose

A Python background agent that runs on **SAP BTP Cloud Foundry** and monitors daily AI Core capacity unit consumption. When consumption approaches a configured monthly spending limit, it sends notifications via **SMTP email** or **SAP Alert Notification Service (ANS)**.

## Why this project is used

A Python background agent that runs on SAP BTP Cloud Foundry and monitors daily AI Core capacity unit consumption. When consumption approaches a configured monthly spending limit, it sends notifications via SMTP email or SAP Alert Notification Service (ANS).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Procfile
- Frameworks/libraries: Unknown / not established
- Dependency names: APScheduler, Flask, gunicorn, python-dotenv, requests, sap-xssec
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: server.py, agent.py, config.py, notifier.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: The app uses **SAP XSUAA** (OAuth2 JWT) to protect the /status, /config, and /trigger endpoints.
- Security: **On BTP:** An xsuaa service instance must be bound to the app (see Step 1). If the binding is missing, all protected endpoints return 401.
- Security: **Locally:** JWT validation is automatically disabled when VCAP_SERVICES is not set — all endpoints are accessible without a token.
- Security: To obtain a token for testing against a deployed instance:

## Evidence and provenance

- README: https://github.com/SAP-samples/btp-ai-core-usage-monitor/blob/main/README.md
- README SHA: 721bd611d6eb8b90900fe0d7616bcc262f3b1d02
- Manifests: requirements.txt
- Sampled source files: server.py, agent.py, config.py, notifier.py
- Git tree state: captured
- Evidence fingerprint: df717b5288fb8283b112e0fb30f7be332365bbe6db2c4ffcdb0f264bad6269a7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
