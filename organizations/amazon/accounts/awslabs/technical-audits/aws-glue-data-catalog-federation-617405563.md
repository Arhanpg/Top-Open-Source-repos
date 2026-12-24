# awslabs/aws-glue-data-catalog-federation

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-glue-data-catalog-federation
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:26:58+00:00

## Project purpose

AWS Glue Data Catalog federation enables you to link your external metastores to AWS Glue Data Catalog. This eliminates the need to migrate your metastore into the AWS Glue Data Catalog in order to leverage other AWS services, such as AWS Lake Formation, Amazon Athena, Amazon Redshift & Amazon EMR.

## Why this project is used

AWS Glue Data Catalog federation enables you to link your external metastores to AWS Glue Data Catalog. This eliminates the need to migrate your metastore into the AWS Glue Data Catalog in order to leverage other AWS services, such as AWS Lake Formation, Amazon Athena, Amazon Redshift & Amazon EMR.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: hive-metastore/glue-catalog-federation-api/src/main/java/software/amazon/awssdk/services/gluecatalogfederation/model/AccessDeniedException.java, hive-metastore/glue-catalog-federation-api/src/main/java/software/amazon/awssdk/services/gluecatalogfederation/model/Actions.java, hive-metastore/glue-catalog-federation-api/src/main/java/software/amazon/awssdk/services/gluecatalogfederation/model/BatchGetDatabaseErrorEntry.java, hive-metastore/glue-catalog-federation-api/src/main/java/software/amazon/awssdk/services/gluecatalogfederation/model/BatchGetDatabaseErrorListCopier.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-glue-data-catalog-federation/blob/master/README.md
- README SHA: dfee6b1909df94500580d35d7a530fc6b435ad4e
- Manifests: hive-metastore/glue-catalog-federation-api/build.gradle.kts, hive-metastore/lambda-function/build.gradle.kts
- Sampled source files: hive-metastore/glue-catalog-federation-api/src/main/java/software/amazon/awssdk/services/gluecatalogfederation/model/AccessDeniedException.java, hive-metastore/glue-catalog-federation-api/src/main/java/software/amazon/awssdk/services/gluecatalogfederation/model/Actions.java, hive-metastore/glue-catalog-federation-api/src/main/java/software/amazon/awssdk/services/gluecatalogfederation/model/BatchGetDatabaseErrorEntry.java, hive-metastore/glue-catalog-federation-api/src/main/java/software/amazon/awssdk/services/gluecatalogfederation/model/BatchGetDatabaseErrorListCopier.java
- Git tree state: captured
- Evidence fingerprint: bcf637b0cf5fa8d810f3218da719e4e4e6bb211c548a27e14f2c824ed951d07f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
