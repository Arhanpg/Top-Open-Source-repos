# aws/amazon-ec2-hibinit-agent

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ec2-hibinit-agent
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:10:58+00:00

## Project purpose

Sets up hibernation support for EC2 instances on supported instance types. On startup, the agent ensures a properly sized swap file exists and configures the kernel and bootloader for hibernation resume. On receiving an ACPI sleep event, the agent enables swap and initiates hibernation. On resume, the agent disables the swap file.

## Why this project is used

Sets up hibernation support for EC2 instances on supported instance types. On startup, the agent ensures a properly sized swap file exists and configures the kernel and bootloader for hibernation resume. On receiving an ACPI sleep event, the agent enables swap and initiates hibernation. On resume, the agent disables the swap file.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Makefile, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: acpid.sleep.sh, setup.py, sleep-handler.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-ec2-hibinit-agent/blob/master/README.md
- README SHA: c8bd5611226ee5ae37cd642d6c9b4b5bc4c09ebb
- Manifests: Makefile, setup.py, packaging/rhel/ec2hibernatepolicy/Makefile
- Sampled source files: acpid.sleep.sh, setup.py, sleep-handler.sh
- Git tree state: captured
- Evidence fingerprint: ce73a98a3a3f5500217bd6e2e331020cc04fbaf076fd1b46ed7c24f38f5e4976

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
