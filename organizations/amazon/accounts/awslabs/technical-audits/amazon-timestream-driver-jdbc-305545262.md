# awslabs/amazon-timestream-driver-jdbc

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-timestream-driver-jdbc
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:33:58+00:00

## Project purpose

This package provides a JDBC driver to Amazon Timestream for Java.

## Why this project is used

This package provides a JDBC driver to Amazon Timestream for Java.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-timestream-jdbc, aws-java-sdk-core, aws-java-sdk-sts, aws-java-sdk-timestreamquery, aws-java-sdk-timestreamwrite, checkstyle, guava, integrationtest, jacoco-maven-plugin, jsoup, jul-to-slf4j, junit-jupiter, maven-checkstyle-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-resources-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, mockito-inline, nexus-staging-maven-plugin, performancetest, properties-maven-plugin, spotbugs-maven-plugin, timestream
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: integrationtest/src/main/java/software/amazon/timestream/integrationtest/ConnectionTest.java, integrationtest/src/main/java/software/amazon/timestream/integrationtest/Constants.java, integrationtest/src/main/java/software/amazon/timestream/integrationtest/DatabaseMetaDataIntegrationTest.java, integrationtest/src/main/java/software/amazon/timestream/integrationtest/DatabaseMetaDataMultiDBMultiTBIntegrationTest.java

## Setup and usage

- GPG Installation: For building signed jar before executing: mvn clean install -Pdeploy the following setup should be done
- GPG Installation: 1. Download and install GPG https://gnupg.org/download/
- GPG Installation: For GPG version 2.1.17 or greater: gpg --full-generate-key
- GPG Installation: For GPG version lower than 2.1.17: gpg --default-new-key-algo rsa4096 --gen-key
- GPG Installation: 3. Export GPG TTY: export GPG_TTY=$(tty)

## Limitations and caveats

- Known Issues: 1. Timestream does not support fully qualified table names.
- Known Issues: 2. Timestream does not support the queries that contain ":" in the column aliases. Tools like Tableau may not work as expected.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-timestream-driver-jdbc/blob/main/README.md
- README SHA: aed31599492ffad6311ce18ea2f1bba9b18e789c
- Manifests: pom.xml, integrationtest/pom.xml, jdbc/pom.xml, performancetest/pom.xml
- Sampled source files: integrationtest/src/main/java/software/amazon/timestream/integrationtest/ConnectionTest.java, integrationtest/src/main/java/software/amazon/timestream/integrationtest/Constants.java, integrationtest/src/main/java/software/amazon/timestream/integrationtest/DatabaseMetaDataIntegrationTest.java, integrationtest/src/main/java/software/amazon/timestream/integrationtest/DatabaseMetaDataMultiDBMultiTBIntegrationTest.java
- Git tree state: captured
- Evidence fingerprint: a69f43da3eaa6946083a9c2679ac94e1096f1bd1dcdf410f4b56c13c87f0e4f9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
