# aws-samples/MSK-monitoring-CloudWatch

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/MSK-monitoring-CloudWatch
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T19:04:29+00:00

## Project purpose

When running Amazon MSK, there are questions which should be addressed:

## Why this project is used

When running Amazon MSK, there are questions which should be addressed:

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

Architecture is not interpreted in evidence-only mode. Sampled source files: aws_msk_metrics_yaml_generator.py

## Setup and usage

- Quickstart: 1. Download _aws_msk_metrics_yaml_generator.py_ and _monitoring-dashboard-amazon-msk_source.yaml_ from this repo and save it in your local directory.
- Quickstart: 2. Execute _aws_msk_metrics_yaml_generator.py_ on your local machine and respond to following prompts to provide inputs
- Quickstart: - MSK provisioned cluster name: _Your cluster name_
- Quickstart: - MSK provisioned cluster region: _Your MSK cluster region_
- Quickstart: - CloudWatch dashboard name: _Name of the CloudWatch dashboard_
- Quickstart: - Number of brokers: _Number of brokers in the cluster to be monitored_
- Quickstart: - Topics (comma seperated values): Comma seperated list of Topic names
- Quickstart: python3 aws_msk_metrics_yaml_generator.py

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/MSK-monitoring-CloudWatch/blob/main/README.md
- README SHA: 83191ddc1a279365598f97e8c5a0f08ccb1b2299
- Manifests: none
- Sampled source files: aws_msk_metrics_yaml_generator.py
- Git tree state: captured
- Evidence fingerprint: f8f156270eec0c112f933abbbdbe2fca28a5bb6ee95e164e9e52dd50b5f5de96

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
