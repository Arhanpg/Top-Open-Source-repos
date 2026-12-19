# GoogleCloudPlatform/bq-pii-classifier

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/bq-pii-classifier
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:22:54+00:00

## Project purpose

BigQuery PII Classifier is an OSS solution to automate the process of discovering and tagging PII data across BigQuery tables and applying column-level access controls to restrict specific PII data types to certain users/groups in certain domains (e.g. business units) based on the confidentiality level of that PII.

## Why this project is used

Automatically discover and tag PII data across BigQuery tables and apply column-level access controls based on confidentiality level.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, HCL, Shell, Smarty, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: bq-pii-classifier, bq-pii-classifier-dispatcher-app, bq-pii-classifier-inspector-app, bq-pii-classifier-library, bq-pii-classifier-tagging-dispatcher-app, commons-lang3, google-cloud-bigquery, google-cloud-dlp, google-cloud-pubsub, google-cloud-storage, gson, jackson-bom, jib-maven-plugin, junit, junit-vintage-engine, libraries-bom, logback-classic, logstash-logback-encoder, mockito-core, protobuf-java, slf4j-api, spring-boot-dependencies, spring-boot-maven-plugin, spring-boot-starter, spring-boot-starter-actuator, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-web, spring-cloud-dependencies
- Build/package tools: Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: helpers/bq-list-locations/main.py, helpers/bq-remote-functions/get-policy-tags/main.py, services/dispatcher-inspection-app/src/main/java/com/google/cloud/pso/bq_pii_classifier/dispatcher/Environment.java, services/dispatcher-inspection-app/src/main/java/com/google/cloud/pso/bq_pii_classifier/dispatcher/InspectionDispatcherController.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/bq-pii-classifier/blob/main/README.md
- README SHA: c5876d3662aa7c9c19fcd2a4f5170e37a90ca2b1
- Manifests: services/pom.xml, helpers/bq-list-locations/requirements.txt, services/dispatcher-inspection-app/pom.xml, services/dispatcher-tagging-app/pom.xml, services/inspector-app/pom.xml, services/library/pom.xml
- Sampled source files: helpers/bq-list-locations/main.py, helpers/bq-remote-functions/get-policy-tags/main.py, services/dispatcher-inspection-app/src/main/java/com/google/cloud/pso/bq_pii_classifier/dispatcher/Environment.java, services/dispatcher-inspection-app/src/main/java/com/google/cloud/pso/bq_pii_classifier/dispatcher/InspectionDispatcherController.java
- Git tree state: captured
- Evidence fingerprint: 22355fc467727d92d9835f08399f73beb9f58323e1f4937091dc259c5e5fa5b7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
