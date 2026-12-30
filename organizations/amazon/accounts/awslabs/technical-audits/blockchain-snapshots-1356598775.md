# awslabs/blockchain-snapshots

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/blockchain-snapshots
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:46:19+00:00

## Project purpose

Bootstrap public-blockchain nodes from current snapshots in Amazon S3 instead of starting from genesis. This repository contains the catalog-driven consumer tooling and the landing page listing active snapshots and Regions.

## Why this project is used

Bootstrap public-blockchain nodes from current snapshots in Amazon S3 instead of starting from genesis. This repository contains the catalog-driven consumer tooling and the landing page listing active snapshots and Regions.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: CSS, HTML, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, zstandard
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: landing/app.js, landing/build-endpoints.sh

## Setup and usage

- Quick start: On an EC2 instance in an active Region, with a prepared EBS or local-NVMe output
- Quick start: volume and an S3 gateway VPC endpoint:
- One-time dependency setup. Elevates package installation only.: ./snapshot.sh --setup

## Limitations and caveats

- Security: See SECURITY.md for vulnerability reporting. Do not report a
- Security: suspected vulnerability through a public GitHub issue.

## Evidence and provenance

- README: https://github.com/awslabs/blockchain-snapshots/blob/main/README.md
- README SHA: 5682b2dfea4ec7db3f29486b285fa1045845fc1d
- Manifests: dist/requirements.txt
- Sampled source files: landing/app.js, landing/build-endpoints.sh
- Git tree state: captured
- Evidence fingerprint: a275410cffd9d884beddfdd8d27bb4fb9d891ee9b30d28a8c91d5cb5e01f6cb0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
