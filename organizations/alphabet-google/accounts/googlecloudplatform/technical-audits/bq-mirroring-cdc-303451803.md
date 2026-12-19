# GoogleCloudPlatform/bq-mirroring-cdc

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/bq-mirroring-cdc
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:21:01+00:00

## Project purpose

This project is a demo of how Change Data Capture can be used to replicate data to Google's BigQuery.

## Why this project is used

This project is a demo of how Change Data Capture can be used to replicate data to Google's BigQuery.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, HCL, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: commons-cli, data-generator, google-cloud-bigquery, google-cloud-bigtable, junit-jupiter, maven-clean-plugin, maven-compiler-plugin, maven-shade-plugin, maven-surefire-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: data-generator/src/main/java/com/google/demo/bigquery/ConversionUtil.java, data-generator/src/main/java/com/google/demo/bigquery/Struct.java, data-generator/src/main/java/com/google/demo/BigQueryService.java, data-generator/src/main/java/com/google/demo/BigtableService.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/bq-mirroring-cdc/blob/main/README.md
- README SHA: 1c7fe7f3494b36af3e1b288210c76c9767db3202
- Manifests: data-generator/pom.xml
- Sampled source files: data-generator/src/main/java/com/google/demo/bigquery/ConversionUtil.java, data-generator/src/main/java/com/google/demo/bigquery/Struct.java, data-generator/src/main/java/com/google/demo/BigQueryService.java, data-generator/src/main/java/com/google/demo/BigtableService.java
- Git tree state: captured
- Evidence fingerprint: c2bd89fd859497296514989094ff427f93e64108e0c68e9e202ab1e8b3ef1b7b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
