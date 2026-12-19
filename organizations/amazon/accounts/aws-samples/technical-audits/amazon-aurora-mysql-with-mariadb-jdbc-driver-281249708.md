# aws-samples/amazon-aurora-mysql-with-mariadb-jdbc-driver

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-aurora-mysql-with-mariadb-jdbc-driver
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:31:38+00:00

## Project purpose

In this lab, we demonstrate how to use the MariaDB JDBC driver also known as MariaDB Connector/J, to connect to an Amazon Aurora cluster. We use a combination of a small custom Java client program, AWS CLI and a terminal to showcase how the automatic failover capability of the connector allows switching rapidly and seamlessly between primary and replica in a failover situation. You can have a quick read through of the following blog post if you do not wish to complete the lab.

## Why this project is used

Using the MariaDB JDBC driver with Amazon Aurora with MySQL compatibility

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk-secretsmanager, jackson-databind, mariadb-java-client, maven-compiler-plugin, maven-shade-plugin, secrets-manager-lambda
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: code/src/main/java/com/amazonaws/mariadbblog/DbClient.java, code/src/main/java/com/amazonaws/mariadbblog/DbClient_InsertRecord.java, code/src/main/java/com/amazonaws/mariadbblog/DbClient_QueryClusterNodes.java, code/.mvn/wrapper/MavenWrapperDownloader.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-aurora-mysql-with-mariadb-jdbc-driver/blob/master/README.md
- README SHA: 86fdbd1b4438af32e8d5d9df40675d2e9ab8519c
- Manifests: code/pom.xml
- Sampled source files: code/src/main/java/com/amazonaws/mariadbblog/DbClient.java, code/src/main/java/com/amazonaws/mariadbblog/DbClient_InsertRecord.java, code/src/main/java/com/amazonaws/mariadbblog/DbClient_QueryClusterNodes.java, code/.mvn/wrapper/MavenWrapperDownloader.java
- Git tree state: captured
- Evidence fingerprint: 378a826d721025db9d31828dc8fdbc98295934d330b6a003fec228c54ab60164

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
