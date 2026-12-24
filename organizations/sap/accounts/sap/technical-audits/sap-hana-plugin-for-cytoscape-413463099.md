# SAP/sap-hana-plugin-for-cytoscape

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/sap-hana-plugin-for-cytoscape
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:06:19+00:00

## Project purpose

The SAP HANA plug-in for Cytoscape is an app to connect Cytoscape to the SAP HANA (Cloud) Property Graph Engine. The current version delivers a basic integration for interacting with Graph Workspaces on SAP HANA.

## Why this project is used

Connect Cytoscape and SAP HANA to enable import, export and visualization of graph data stored in SAP HANA.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: api-bundle, junit, maven-antrun-plugin, maven-bundle-plugin, maven-compiler-plugin, maven-dependency-plugin, maven-failsafe-plugin, ngdbc, osgi.core, pax-logging-api, pax-logging-service, sap-hana-plugin-for-cytoscape
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/sap/db/util/SocketUtils.java, src/main/java/org/sap/cytoscape/internal/CyActivator.java, src/main/java/org/sap/cytoscape/internal/exceptions/GraphInconsistencyException.java, src/main/java/org/sap/cytoscape/internal/exceptions/HanaConnectionManagerException.java

## Setup and usage

- Download and Installation via Cytoscape App Store: The easiest way to install the plug-in is directly through the Cytoscape App Store. Open Cytoscape, navigate to Apps > App Manager, search for **SAP HANA**, and click Install. After installation, the plug-in is available under Apps > SAP HANA.
- Local Installation: After building, copy the JAR into Cytoscape's apps folder and restart Cytoscape:
- Local Installation: cp target/sap-hana-plugin-for-cytoscape- .jar \
- Local Installation: ~/CytoscapeConfiguration/3/apps/installed/

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/sap-hana-plugin-for-cytoscape/blob/main/README.md
- README SHA: 4857ccb1e7b646225272a36df106c29ceeaf54bf
- Manifests: pom.xml
- Sampled source files: src/main/java/com/sap/db/util/SocketUtils.java, src/main/java/org/sap/cytoscape/internal/CyActivator.java, src/main/java/org/sap/cytoscape/internal/exceptions/GraphInconsistencyException.java, src/main/java/org/sap/cytoscape/internal/exceptions/HanaConnectionManagerException.java
- Git tree state: captured
- Evidence fingerprint: 5f0f14914e675ac9b2bb66590e1c872da228e13f3f7959564e7e379a63f54c63

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
