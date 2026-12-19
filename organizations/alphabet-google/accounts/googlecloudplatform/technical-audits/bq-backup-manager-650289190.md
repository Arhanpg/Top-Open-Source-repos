# GoogleCloudPlatform/bq-backup-manager

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/bq-backup-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:17:18+00:00

## Project purpose

BigQuery Backup Manager is an open-source solution that enables BigQuery customers defining a flexible backup strategy to all of their BigQuery folders, projects, datasets and tables while automating the recurrent backup operations at scale. The solution offers two backup methods for each table: BigQuery snapshots and BigQuery exports to Cloud Storage

## Why this project is used

BigQuery Backup Manager is an open-source solution that enables BigQuery customers defining a flexible backup strategy to all of their BigQuery folders, projects, datasets and tables while automating the recurrent backup operations at scale. The solution offers two backup methods for each table: BigQuery snapshots and BigQuery exports to Cloud Storage

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, HCL, Shell, Smarty
- Frameworks/libraries: Unknown / not established
- Dependency names: bq-snapshot-manager-configurator-app, bq-snapshot-manager-dispatcher-app, bq-snapshot-manager-lib, bq-snapshot-manager-snapshoter-bq-app, bq-snapshot-manager-snapshoter-gcs-app, bq-snapshoter-manager, commons-lang3, functions-framework-api, google-api-services-cloudresourcemanager, google-api-services-iam, google-cloud-bigquery, google-cloud-datastore, google-cloud-pubsub, google-cloud-storage, gson, jib-maven-plugin, junit, junit-vintage-engine, libraries-bom, logback-classic, logstash-logback-encoder, maven-surefire-plugin, mockito-core, protobuf-java, slf4j-api, snakeyaml, spring-boot-dependencies, spring-boot-maven-plugin, spring-boot-starter, spring-boot-starter-actuator, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-web, spring-cloud-dependencies
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: services/configurator-app/src/main/java/com/google/cloud/pso/bq_snapshot_manager/configurator/ConfiguratorController.java, services/configurator-app/src/main/java/com/google/cloud/pso/bq_snapshot_manager/configurator/Environment.java, services/dispatcher-app/src/main/java/com/google/cloud/pso/bq_snapshot_manager/dispatcher/DispatcherController.java, services/dispatcher-app/src/main/java/com/google/cloud/pso/bq_snapshot_manager/dispatcher/Environment.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/bq-backup-manager/blob/main/README.md
- README SHA: 0a512d94001d33c09fb2d50e34b8be704ad9ab61
- Manifests: services/pom.xml, services/configurator-app/pom.xml, services/dispatcher-app/pom.xml, services/library/pom.xml, services/snapshoter-bq-app/pom.xml, services/snapshoter-gcs-app/pom.xml
- Sampled source files: services/configurator-app/src/main/java/com/google/cloud/pso/bq_snapshot_manager/configurator/ConfiguratorController.java, services/configurator-app/src/main/java/com/google/cloud/pso/bq_snapshot_manager/configurator/Environment.java, services/dispatcher-app/src/main/java/com/google/cloud/pso/bq_snapshot_manager/dispatcher/DispatcherController.java, services/dispatcher-app/src/main/java/com/google/cloud/pso/bq_snapshot_manager/dispatcher/Environment.java
- Git tree state: captured
- Evidence fingerprint: c8931529b8f5a58a66df6b0388ce5cc55a6022e2b3b315c14dfdacdcf4fac92b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
