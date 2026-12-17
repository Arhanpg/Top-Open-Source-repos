# SAP-samples/joule-gui-automation-and-integration

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/joule-gui-automation-and-integration
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:24:17+00:00

## Project purpose

This repository collects sample Joule capabilities that demonstrate two complementary integration patterns between Joule and the SAP Business Client / SAP GUI for Windows:

## Why this project is used

Sample Joule capabilities for SAP GUI for Windows

## Core features

- **joule.ext** is the reserved namespace for **customer extensibility**. A user with the Joule **Extensibility role** can only create and update capabilities und: **joule.ext** is the reserved namespace for **customer extensibility**. A user with the Joule **Extensibility role** can only create and update capabilities under joule.ext.* — this is the intended namespace for your own capabilities on a tenant you don't own SAP-namespace deploy rights for.
  - Evidence: README.md#🏷️ Capability Namespace — com.sap.das.demo vs. joule.ext
- **com.sap.das.demo** (and other com.sap.* namespaces) are SAP-owned. Updating capabilities there requires the broader **Capability Developer + Admin** role and : **com.sap.das.demo** (and other com.sap.* namespaces) are SAP-owned. Updating capabilities there requires the broader **Capability Developer + Admin** role and is not the right home for customer-authored content.
  - Evidence: README.md#🏷️ Capability Namespace — com.sap.das.demo vs. joule.ext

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

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/joule-gui-automation-and-integration/blob/main/README.md
- README SHA: a23a36f2cd26669e4f02a312b227b95305d57283
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 5c2edd61dd68f3ed4ab0850fb2d8f8ac188a9c6f4c5941c86a7bd4b902e7f9fe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
