# awslabs/aws-glue-data-catalog-client-for-apache-hive-metastore

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-glue-data-catalog-client-for-apache-hive-metastore
- Default branch: branch-3.4.0
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:25:22+00:00

## Project purpose

The AWS Glue Data Catalog is a fully managed, Apache Hive Metastore compatible, metadata repository. Customers can use the Data Catalog as a central repository to store structural and operational metadata for their data.

## Why this project is used

The AWS Glue Data Catalog is a fully managed, Apache Hive Metastore compatible, metadata repository. Customers can use the Data Catalog as a central repository to store structural and operational metadata for their data.  AWS Glue provides out-of-box integration with Amazon EMR that enables customers to use the AWS Glue Data Catalog as an external Hive Metastore.  This is an open-source implementation of the Apache Hive Metastore client on Amazon EMR clusters that uses the AWS Glue Data Catalog as an external Hive Metastore. It serves as a reference implementation for building a Hive Metastore-compatible client that connects to the AWS Glue Data Catalog. It may be ported to other Hive Metastore-compatible platforms such as other Hadoop and Apache Spark distributions

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-glue-datacatalog-client-common, aws-glue-datacatalog-hive-client, aws-glue-datacatalog-hive3-client, aws-glue-datacatalog-spark-client, aws-java-sdk-core, aws-java-sdk-glue, guava, hadoop-common, hadoop-mapreduce-client-core, hamcrest-library, hive-exec, hive-metastore, httpclient, junit, maven-assembly-plugin, maven-checkstyle-plugin, maven-compiler-plugin, maven-eclipse-plugin, maven-jar-plugin, maven-project-info-reports-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, powermock-api-mockito, powermock-module-junit4, shims, shims-common, shims-loader
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws-glue-datacatalog-client-common/src/main/java/com/amazonaws/glue/catalog/converters/BaseCatalogToHiveConverter.java, aws-glue-datacatalog-client-common/src/main/java/com/amazonaws/glue/catalog/converters/CatalogToHiveConverter.java, aws-glue-datacatalog-client-common/src/main/java/com/amazonaws/glue/catalog/converters/CatalogToHiveConverterFactory.java, aws-glue-datacatalog-client-common/src/main/java/com/amazonaws/glue/catalog/converters/ConverterUtils.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-glue-data-catalog-client-for-apache-hive-metastore/blob/branch-3.4.0/README.md
- README SHA: fd897a90cd5e3a00ac2ce6a1774f9b32bbcc8f86
- Manifests: pom.xml, aws-glue-datacatalog-client-common/pom.xml, aws-glue-datacatalog-hive3-client/pom.xml, aws-glue-datacatalog-spark-client/pom.xml, shims/pom.xml, shims/common/pom.xml
- Sampled source files: aws-glue-datacatalog-client-common/src/main/java/com/amazonaws/glue/catalog/converters/BaseCatalogToHiveConverter.java, aws-glue-datacatalog-client-common/src/main/java/com/amazonaws/glue/catalog/converters/CatalogToHiveConverter.java, aws-glue-datacatalog-client-common/src/main/java/com/amazonaws/glue/catalog/converters/CatalogToHiveConverterFactory.java, aws-glue-datacatalog-client-common/src/main/java/com/amazonaws/glue/catalog/converters/ConverterUtils.java
- Git tree state: captured
- Evidence fingerprint: 49da87d87bf08eb4eac2c355d7d1e0b5b38693dbca9eeac5064d14f1ddeda01a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
