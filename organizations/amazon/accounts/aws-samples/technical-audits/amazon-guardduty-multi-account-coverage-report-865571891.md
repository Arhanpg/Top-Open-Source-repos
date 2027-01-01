# aws-samples/amazon-guardduty-multi-account-coverage-report

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-guardduty-multi-account-coverage-report
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:51:20+00:00

## Project purpose

This script will query up to all accounts/regions and retrieve guardduty coverage

## Why this project is used

This script will query up to all accounts/regions and retrieve guardduty coverage

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: guard_duty_coverage_multi_account.py, iterate.py

## Setup and usage

- Usage: python3 -m venv .venv
- Usage: source .venv/bin/activate
- Usage: python3 -m pip install -r requirements.txt --no-cache-dir
- Usage: python3 guard_duty_coverage_multi_account.py --all-accounts --all-regions

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-guardduty-multi-account-coverage-report/blob/main/README.md
- README SHA: 6e7961558411e0ecafb86d2a8ffd05e4a0725c5f
- Manifests: requirements.txt
- Sampled source files: guard_duty_coverage_multi_account.py, iterate.py
- Git tree state: captured
- Evidence fingerprint: 7179af66238ef192a19b7952da9952945726d19d218cd3bd3d041a72b59ce434

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
