# SAP-samples/s4hana-hana-audit-policies

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/s4hana-hana-audit-policies
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:53:40+00:00

## Project purpose

> **Last checked:** December 2026 – the policy templates in this repository are regularly reviewed and maintained.

## Why this project is used

Templates for SAP HANA audit policies of SAP S/4HANA systems.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Download and Installation: Information how to list and adjust HANA audit policies can be found on SAP HANA Platform on the SAP Help Portal.

## Limitations and caveats

- Known Issues: - If technical users (e.g. ABAP Database user , SAPHANADB, SAPDBCTRL) are not handled as described in the SQL files, a high number of HANA audit log events might be generated.
- Known Issues: - If the global minimal retention period limit (INI parameter minimal_retention_period) is higher than the minimum period in a HANA audit policy, creation of the policy will fail.
- Known Issues: - Additional comments for every policy are provided. Take them into consideration before activating a policy.

## Evidence and provenance

- README: https://github.com/SAP-samples/s4hana-hana-audit-policies/blob/main/README.md
- README SHA: d1cfc6934aa8742274119eb5dbede37100703e9d
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 078ba10472bb1468584e08f0489d877e8f2b5394efa2294abb236f6356e3a050

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
