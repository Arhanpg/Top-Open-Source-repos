# SAP-samples/xsc-cap-migration

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/xsc-cap-migration
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:21:09+00:00

## Project purpose

The SAP HANA Application Migration extension enables users to migrate XS Classic applications packaged either as a Delivery Unit or as a Package into SAP Cloud Application Programming Model (CAP) projects, targeting SAP HANA Cloud as the database.

## Why this project is used

The SAP HANA application migration assistant demonstrates the migration of XSC application database artefacts to SAP Cloud Application Programming model with SAP HANA Cloud as a database

## Core features

- Creating proxy cds for cross container schema: Creating proxy cds for cross container schema
  - Evidence: README.md#Unsupported Features
- Following Artifacts are not currently supported '.hdbreptask'.: Following Artifacts are not currently supported '.hdbreptask'.
  - Evidence: README.md#Unsupported Features
- For Virtual table, refer VirtualTable.md: For Virtual table, refer VirtualTable.md
  - Evidence: README.md#Unsupported Features
- If the source files have any errors, the migration of the Delivery Unit or Package by the SAP HANA Application Migration will fail. For example: If the javascri: If the source files have any errors, the migration of the Delivery Unit or Package by the SAP HANA Application Migration will fail. For example: If the javascript files have unknown characters like NUL, the migration will fail with errors. Please check the output logs for the error messages.
  - Evidence: README.md#Unsupported Features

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

- Choose Your Development Platform: The SAP HANA Application Migration extension supports two development platforms:
- Known Issues in SAP HANA Application Migration: - Some artifacts which are currently not supported in the SAP HANA Application Migration require manual remodeling before deployment. You can find detailed information on manually migrating these artifacts in the following link.
- Known Issues in SAP HANA Application Migration: - *Entity Imports:* Namespaces in .hdbcds may break using statements
- Known Issues in SAP HANA Application Migration: - *Role Definitions:* xsprivileges are not automatically mapped to @requires or security roles
- Known Issues in SAP HANA Application Migration: - *Custom SQL Logic:* Complex logic in procedures or views and cases where table is an input, may need manual refactoring
- Known Issues in SAP HANA Application Migration: - *Shared Services:* Same entity exposed across multiple services. CAP requires disambiguation

## Evidence and provenance

- README: https://github.com/SAP-samples/xsc-cap-migration/blob/main/README.md
- README SHA: 663c54a8f78b7013ab51641afcbc2ea01e70565b
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: f5179d97fbcee042ca74796829f591931f75de1a39f7c4d0f48aa9471c09acae

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
