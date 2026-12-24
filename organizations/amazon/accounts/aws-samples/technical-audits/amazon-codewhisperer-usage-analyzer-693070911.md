# aws-samples/amazon-codewhisperer-usage-analyzer

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-codewhisperer-usage-analyzer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:16:35+00:00

## Project purpose

The Amazon CodeWhisperer usage analyzer is used to perform analysis on code suggestions and security scans for Organizations using the CodeWhisperer professional tier.

## Why this project is used

The Amazon CodeWhisperer usage analyzer is used to perform analysis on code suggestions and security scans for Organizations using the CodeWhisperer professional tier.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk-lib, cdk-nag, constructs
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.py, pipeline/__init__.py, pipeline/cloudtrail.py, pipeline/code_whisperer_professional_edition_analysis_stack.py

## Setup and usage

- Usage Analyzer for Amazon CodeWhisperer: The Amazon CodeWhisperer usage analyzer is used to perform analysis on code suggestions and security scans for Organizations using the CodeWhisperer professional tier.
- Usage Analyzer for Amazon CodeWhisperer: Once deployed all code suggestions and security scans will publish metrics into a data pipeline, which will make the information readily available to query via Amazon Athena. With these metrics you can write queries that are capable of reporting on usage and attributing total spend to a particular user or group.

## Limitations and caveats

- How many security scans have we run?: COUNT(*) as "total_scans"
- How many security scans have we run?: "codewhisperer_events"."codewhispererevents"
- How many security scans have we run?: "event_type"='SecurityScanInvocation'
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-codewhisperer-usage-analyzer/blob/main/README.md
- README SHA: 281197c029f79b6b0f1e59917de97156f47c091f
- Manifests: requirements.txt
- Sampled source files: app.py, pipeline/cloudtrail.py, pipeline/code_whisperer_professional_edition_analysis_stack.py
- Git tree state: captured
- Evidence fingerprint: 931ee644250761457bdadafeb616177eb4fe62c3074ebeefbb0808d0ae7ea6d2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
