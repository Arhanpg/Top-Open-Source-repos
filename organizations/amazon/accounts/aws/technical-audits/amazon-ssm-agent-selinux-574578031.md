# aws/amazon-ssm-agent-selinux

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ssm-agent-selinux
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:14:56+00:00

## Project purpose

This is the SELinux policy for AWS SSM agent. Install this policy to confine your SSM agent processes.

## Why this project is used

SELinux policy to confine Amazon SSM agent

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Roff, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: amazon_ssm_agent.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- mls - Multi Level Security protection.: Clone the repository, build and install using the commands below:
- mls - Multi Level Security protection.: git clone https://github.com/aws/amazon-ssm-agent-selinux.git
- mls - Multi Level Security protection.: cd amazon-ssm-agent-selinux
- mls - Multi Level Security protection.: chmod +x amazon_ssm_agent.sh
- mls - Multi Level Security protection.: sudo ./amazon_ssm_agent.sh
- mls - Multi Level Security protection.: Reboot the instance and verify that your instance is in enforcing mode or permissive mode as chosen:
- mls - Multi Level Security protection.: SELinux status: enabled
- mls - Multi Level Security protection.: SELinuxfs mount: /sys/fs/selinux

## Evidence and provenance

- README: https://github.com/aws/amazon-ssm-agent-selinux/blob/main/README.md
- README SHA: 47b08b48cbd9889a8a9ddfa24078448fb5fc62a0
- Manifests: none
- Sampled source files: amazon_ssm_agent.sh
- Git tree state: captured
- Evidence fingerprint: 4c341367636732cd3381be579323b2a95913c238473f1f09f52d3e9de3b7cdc5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
