# Azure/VM-cross-zone-recovery-private-preview

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/VM-cross-zone-recovery-private-preview
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:01:58+00:00

## Project purpose

**Zone resilience for Azure VMs is now in public preview.** For current requirements and step-by-step instructions, see Zone resilience for Azure VMs on Microsoft Learn.

## Why this project is used

**Zone resilience for Azure VMs is now in public preview.** For current requirements and step-by-step instructions, see Zone resilience for Azure VMs on Microsoft Learn.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell, Bicep
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

- Key limitations: - Failover is limited to another availability zone in the same region. It doesn't protect against regional outages or outages that affect multiple zones.
- Key limitations: - Failover can fail if the target zone has insufficient capacity for the VM size.
- Key limitations: - Locally redundant storage (LRS) disks, ephemeral OS disks, Premium SSD v2, Ultra Disks, Standard HDD managed disks, and data disks with write acceleration aren't supported.
- Key limitations: - VM scale sets, availability set VMs, and Spot VMs aren't supported.
- Key limitations: - Azure Site Recovery, on-demand capacity reservations, dedicated hosts, and proximity placement groups aren't supported for VMs with zone resilience enabled.
- Key limitations: - The feature doesn't provide automatic failover, application-level consistency, traffic failover, recovery plans, or failback orchestration.
- Key limitations: See the full limitations before enabling the feature.

## Evidence and provenance

- README: https://github.com/Azure/VM-cross-zone-recovery-private-preview/blob/main/README.md
- README SHA: 9356ca14b94e5f0f87d235eee60c3ccd9de0c090
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 467550f2146cbb2a9becd332c54d0aaa42a5480b47f92290d346c4fc7d650064

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
