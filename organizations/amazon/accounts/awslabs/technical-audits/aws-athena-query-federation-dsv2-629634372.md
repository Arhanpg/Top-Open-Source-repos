# awslabs/aws-athena-query-federation-dsv2

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-athena-query-federation-dsv2
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:29:02+00:00

## Project purpose

This repository contains an adapter library and adapted connectors to make Athena Query Federation work on Spark.

## Why this project is used

This repository contains an adapter library and adapted connectors to make Athena Query Federation work on Spark.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: arrow-memory-core, arrow-memory-netty, arrow-vector, athena-aws-cmdb, athena-aws-cmdb-dsv2, athena-cloudwatch, athena-cloudwatch-dsv2, athena-cloudwatch-metrics, athena-cloudwatch-metrics-dsv2, athena-dynamodb, athena-dynamodb-dsv2, athena-federation-sdk-dsv2, aws-athena-federation-sdk, aws-athena-query-federation-dsv2, aws-java-sdk-sts, dependency-check-maven, jackson-annotations, jackson-core, jackson-databind, jackson-dataformat-cbor, jackson-datatype-jsr310, jacoco-maven-plugin, jcl-over-slf4j, junit, junit-bom, junit-jupiter-api, junit-jupiter-engine, junit-vintage-engine, license-maven-plugin, log4j-api, log4j-core, log4j-slf4j-impl, log4j-slf4j2-impl, maven-compiler-plugin, maven-dependency-plugin, maven-failsafe-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-shade-plugin, maven-shade-plugin.log4j2-cachefile-transformer, maven-source-plugin, maven-surefire-plugin, nexus-staging-maven-plugin, slf4j-api, spark-sql_2.12
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: athena-aws-cmdb-dsv2/src/main/java/com/amazonaws/athena/connectors/dsv2/aws/cmdb/AwsCmdbAdapterDefinition.java, athena-aws-cmdb-dsv2/src/main/java/com/amazonaws/athena/connectors/dsv2/aws/cmdb/AwsCmdbTableProvider.java, athena-cloudwatch-dsv2/src/main/java/com/amazonaws/athena/connectors/dsv2/cloudwatch/CloudwatchAdapterDefinition.java, athena-cloudwatch-dsv2/src/main/java/com/amazonaws/athena/connectors/dsv2/cloudwatch/CloudwatchTableProvider.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-athena-query-federation-dsv2/blob/main/README.md
- README SHA: b94ff7939269a89255d2e85b72cd7929fc59e6ab
- Manifests: pom.xml, athena-aws-cmdb-dsv2/pom.xml, athena-cloudwatch-dsv2/pom.xml, athena-cloudwatch-metrics-dsv2/pom.xml, athena-dynamodb-dsv2/pom.xml, athena-federation-sdk-dsv2/pom.xml
- Sampled source files: athena-aws-cmdb-dsv2/src/main/java/com/amazonaws/athena/connectors/dsv2/aws/cmdb/AwsCmdbAdapterDefinition.java, athena-aws-cmdb-dsv2/src/main/java/com/amazonaws/athena/connectors/dsv2/aws/cmdb/AwsCmdbTableProvider.java, athena-cloudwatch-dsv2/src/main/java/com/amazonaws/athena/connectors/dsv2/cloudwatch/CloudwatchAdapterDefinition.java, athena-cloudwatch-dsv2/src/main/java/com/amazonaws/athena/connectors/dsv2/cloudwatch/CloudwatchTableProvider.java
- Git tree state: captured
- Evidence fingerprint: 1b37a6d6473005529efb723b9baaacc33464f2380f4f6210757baad5820a12d9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
