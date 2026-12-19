# SAP-samples/sap-commerce-clusterhac

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/sap-commerce-clusterhac
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:01:41+00:00

## Project purpose

Hybris Administration Console (HAC) is an essential tool for managing and monitoring an SAP Commerce Cloud infrastructure. In a CCv2 environment, HAC cannot be deployed on frontend (API) or background processing nodes, which makes it difficult to apply the same changes — property configuration, script execution, cache management, thread dumps, JDBC logging — across all nodes simultaneously.

## Why this project is used

Adds cluster-aware administration tabs to SAP Commerce HAC, letting operators broadcast Groovy scripts, thread dumps, cache inspection, config changes, SQL logging, and heap dump triggers across all cluster nodes at once.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, JavaScript, CSS, Groovy
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: clusterhac/hac/src/de/hybris/platform/hac/controller/ClusterCacheController.java, clusterhac/hac/src/de/hybris/platform/hac/controller/ClusterConfigurationController.java, clusterhac/hac/src/de/hybris/platform/hac/controller/ClusterDatabaseController.java, clusterhac/hac/src/de/hybris/platform/hac/controller/ClusterHacController.java

## Setup and usage

- Download and Installation: 1. Copy the clusterhac extension folder (in this repository) into hybris/bin/custom/.
- Download and Installation: 2. Add clusterhac to the localextensions.xml:
- Download and Installation: 3. Run a system update or build and deploy.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/sap-commerce-clusterhac/blob/main/README.md
- README SHA: f79f677e2903867a007f4ee050271e11b230fe45
- Manifests: none
- Sampled source files: clusterhac/hac/src/de/hybris/platform/hac/controller/ClusterCacheController.java, clusterhac/hac/src/de/hybris/platform/hac/controller/ClusterConfigurationController.java, clusterhac/hac/src/de/hybris/platform/hac/controller/ClusterDatabaseController.java, clusterhac/hac/src/de/hybris/platform/hac/controller/ClusterHacController.java
- Git tree state: captured
- Evidence fingerprint: 5e960bf7ac48a33079a31ce9876b8edc9dea51273c45755cee62a4b27e8ddd21

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
