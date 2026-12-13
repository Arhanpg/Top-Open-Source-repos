# awslabs/amazon-qldb-export-processor-java

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-qldb-export-processor-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:53:38+00:00

## Project purpose

This library makes it easy to process and use data in QLDB exports. It handles the logic of downloading and parsing the export's files from S3 and iterating over the ledger blocks in the sequential order in which they were committed to the ledger. As the export processor encounters ledger blocks and document revisions in the export, it passes those objects into BlockVisitor and RevisionVisitor objects to do whatever work is required.

## Why this project is used

This library makes it easy to process and use data in QLDB exports. It handles the logic of downloading and parsing the export's files from S3 and iterating over the ledger blocks in the sequential order in which they were committed to the ledger. As the export processor encounters ledger blocks and document revisions in the export, it passes those objects into BlockVisitor and RevisionVisitor objects to do whatever work is required.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-kinesis-client, amazon-qldb-driver-java, amazon-qldb-export-processor, amazon-qldb-ledger-load, aws-lambda-java-core, aws-lambda-java-events, aws-lambda-java-log4j2, commons-cli, ion-java, junit-jupiter, log4j-api, log4j-core, log4j-slf4j-impl, maven-assembly-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-jxr-plugin, maven-shade-plugin, maven-shade-plugin.log4j2-cachefile-transformer, maven-site-plugin, maven-source-plugin, maven-surefire-plugin, maven-surefire-report-plugin, nexus-staging-maven-plugin, qldb, s3, sns, sqs
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/bash/export-pretty-print.sh, src/main/bash/load-ledger-sequential.sh, src/main/bash/load-ledger-sns.sh, src/main/bash/load-ledger-sqs.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-qldb-export-processor-java/blob/main/README.md
- README SHA: eeef3590d3d6cdbaf260d01144e939fde06905b4
- Manifests: pom.xml
- Sampled source files: src/main/bash/export-pretty-print.sh, src/main/bash/load-ledger-sequential.sh, src/main/bash/load-ledger-sns.sh, src/main/bash/load-ledger-sqs.sh
- Git tree state: captured
- Evidence fingerprint: bf552f7b4b1dbcb0a5fb84090de876afdf525e045cd5167fd177d5eadb691af7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
