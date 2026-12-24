# SAP-samples/xsa-cap-migration

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/xsa-cap-migration
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:17:46+00:00

## Project purpose

SAP HANA Interactive Education or SHINE is a demo application that includes the following features:

## Why this project is used

A sample application that demonstrates the migration of XSA-based application to SAP Cloud Application Programming model and Hana Cloud.

## Core features

- Convert Calculated field to regular field and use the @sql.append annotation above the field to add the calculation as below example: Convert Calculated field to regular field and use the @sql.append annotation above the field to add the calculation as below example
  - Evidence: README.md#1.2.2: Remove or Modify the Unsupported database features:
- Based on the advanced odata annotations, convert it to the CAP structure.: Based on the advanced odata annotations, convert it to the CAP structure.
  - Evidence: README.md#1.2.2: Remove or Modify the Unsupported database features:
- We can use @cds.persistence.udf for User-Defined Functions in the Calculation view.: We can use @cds.persistence.udf for User-Defined Functions in the Calculation view.
  - Evidence: README.md#1.2.2: Remove or Modify the Unsupported database features:
- We can use the @cds.persistence.exists and @cds.persistence.calcview to expose the Calculation views. Eg: datamodel.cds: We can use the @cds.persistence.exists and @cds.persistence.calcview to expose the Calculation views. Eg: datamodel.cds
  - Evidence: README.md#1.2.2: Remove or Modify the Unsupported database features:
- Modify the using statements in the cds files to point to the correct definitions.: Modify the using statements in the cds files to point to the correct definitions.
  - Evidence: README.md#1.2.2: Remove or Modify the Unsupported database features:

## Technology stack

- Languages: JavaScript, XSLT, Smarty
- Frameworks/libraries: Unknown / not established
- Dependency names: @sap/cds, @sap/hdi-deploy, child_process, fs, fs-extra, glob, path, readline, saxon-js, shelljs, xslt3
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: migration-script/index.js, migration-script/renameStrategy/cdsStrategy.js, migration-script/renameStrategy/charReplacementSingleQuoteStrategy.js, migration-script/renameStrategy/charReplacementStrategy.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Known Issues: - Part of XSJS Javascript code can be reused in CAP but it's not the recommended approach as there are Sync/Async problems for Node.js > 16 and the xsjs module is not supported for Node.js > 14
- Known Issues: - There is No Option to select the specific containers to migrate so it will migrate all the containers in the given space.

## Evidence and provenance

- README: https://github.com/SAP-samples/xsa-cap-migration/blob/main/README.md
- README SHA: 448b2b1d5a2932f040a6c1dbb9c57b0f1262e07b
- Manifests: migration-script/package.json, examples/hdbcds/db/package.json, examples/hdbtable/db/package.json
- Sampled source files: migration-script/index.js, migration-script/renameStrategy/cdsStrategy.js, migration-script/renameStrategy/charReplacementSingleQuoteStrategy.js, migration-script/renameStrategy/charReplacementStrategy.js
- Git tree state: captured
- Evidence fingerprint: 5c9beabd464cd76fed80cab978b8c9944d2a355f3ecc392148e93af90d74802e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
