# GoogleCloudPlatform/enterprise-linux-stig-builder

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/enterprise-linux-stig-builder
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:30:56+00:00

## Project purpose

The Enterprise Linux STIG Builder project is a Google Cloud Build automation to produce a [DISA STIG][disa-stig]-compliant RHEL 8 image, as well as an [OpenSCAP][openscap] Compliance report.

## Why this project is used

The Enterprise Linux STIG Builder project is a Google Cloud Build automation to produce a DISA STIG-compliant RHEL 8 image, as well as an OpenSCAP Compliance report.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, HCL, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: build-image/additional-configurations.sh, build-image/fix-partitions.sh, build-image/reboot.sh, build-image/remediate.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/enterprise-linux-stig-builder/blob/main/README.md
- README SHA: e002d188bf628ab563093b9d06275ec2c3ce65de
- Manifests: Makefile, packer-cloud-builder/Dockerfile
- Sampled source files: build-image/additional-configurations.sh, build-image/fix-partitions.sh, build-image/reboot.sh, build-image/remediate.sh
- Git tree state: captured
- Evidence fingerprint: c321453353ace319866f1fd8b88437171cd1f7ed83e1d24efe72f3dd51b645a4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
