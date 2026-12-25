# aws/aws-secretsmanager-jdbc

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-secretsmanager-jdbc
- Default branch: v2
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:20:44+00:00

## Project purpose

The **AWS Secrets Manager JDBC Library** enables Java developers to easily connect to SQL databases using secrets stored in AWS Secrets Manager.

## Why this project is used

The AWS Secrets Manager JDBC Library enables Java developers to easily connect to SQL databases using secrets stored in AWS Secrets Manager.

## Core features

- Provides wrappers to common JDBC drivers enabling simple database connectivity: Provides wrappers to common JDBC drivers enabling simple database connectivity
  - Evidence: README.md#Features
- Provides database connection pooling support through c3p0: Provides database connection pooling support through c3p0
  - Evidence: README.md#Features

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-crt-client, aws-secretsmanager-caching-java, aws-secretsmanager-jdbc, central-publishing-maven-plugin, jackson-databind, jacoco-maven-plugin, junit-jupiter-engine, lombok, maven-checkstyle-plugin, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, netty-nio-client, secretsmanager, slf4j-simple, spotbugs-annotations, spotbugs-maven-plugin, system-stubs-jupiter
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/secretsmanager/sql/AWSSecretsManagerDb2Driver.java, src/main/java/com/amazonaws/secretsmanager/sql/AWSSecretsManagerDriver.java, src/main/java/com/amazonaws/secretsmanager/sql/AWSSecretsManagerMariaDBDriver.java, src/main/java/com/amazonaws/secretsmanager/sql/AWSSecretsManagerMSSQLServerDriver.java

## Setup and usage

- Usage: The recommended way to use the SQL Connection Library is to consume it from Maven. The latest released version can be found at: https://mvnrepository.com/artifact/com.amazonaws.secretsmanager/aws-secretsmanager-jdbc
- Usage: com.amazonaws.secretsmanager
- Usage: aws-secretsmanager-jdbc
- Usage: To use the latest build (pre-release), don't forget to enable the download of snapshot jars from Maven.
- Usage: https://aws.oss.sonatype.org/content/repositories/snapshots
- Usage Example: We provide database drivers that intercept calls to real database drivers and replace secret IDs with actual login credentials.
- Usage Example: This prevents hard-coding database credentials into your application code.
- Usage Example: The following is an example which uses the secret to resolve both the endpoint and the login credentials.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-secretsmanager-jdbc/blob/v2/README.md
- README SHA: df314d09187f2fe00700afd28571ea7b2d547fcc
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/secretsmanager/sql/AWSSecretsManagerDb2Driver.java, src/main/java/com/amazonaws/secretsmanager/sql/AWSSecretsManagerDriver.java, src/main/java/com/amazonaws/secretsmanager/sql/AWSSecretsManagerMariaDBDriver.java, src/main/java/com/amazonaws/secretsmanager/sql/AWSSecretsManagerMSSQLServerDriver.java
- Git tree state: captured
- Evidence fingerprint: 154779ea0dc633249631204da0f8cd82cf4da1edbc8d159277b0d410df1a7053

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
