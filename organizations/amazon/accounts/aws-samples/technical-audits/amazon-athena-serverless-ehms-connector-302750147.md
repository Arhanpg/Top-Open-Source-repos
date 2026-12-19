# aws-samples/amazon-athena-serverless-ehms-connector

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-athena-serverless-ehms-connector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:19:34+00:00

## Project purpose

This project is an implementation of https://github.com/awslabs/aws-athena-hive-metastore. It uses Embedded Hive metastore client to connect to RDS Hive metastore directly from Athena/Lambda without the need for an EMR cluster or Thrift server. To make this approach truly serverless, it is highly recommended that an S3 location is chosen as Hive meta warehouse. The source code includes the reference project implementation code and it is a Maven project with the following modules.

## Why this project is used

This project is an implementation of https://github.com/awslabs/aws-athena-hive-metastore. It uses Embedded Hive metastore client to connect to RDS Hive metastore directly from Athena/Lambda without the need for an EMR cluster or Thrift server. To make this approach truly serverless, it is highly recommended that an S3 location is chosen as Hive meta warehouse. The source code includes the reference project implementation code and it is a Maven project with the following modules.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: *, aws-java-sdk-bom, aws-java-sdk-core, aws-java-sdk-kms, aws-java-sdk-lambda, aws-java-sdk-s3, aws-lambda-java-core, aws-lambda-java-events, commons-beanutils, commons-beanutils-core, commons-cli, commons-collections, commons-configuration, commons-io, commons-logging, datanucleus-api-jdo, datanucleus-core, datanucleus-rdbms, disruptor, fastutil, gson, guava, hadoop-auth, hadoop-aws, hadoop-client, hadoop-common, hadoop-hdfs, hadoop-mapreduce-client-app, hadoop-mapreduce-client-core, hadoop-mapreduce-client-jobclient, hadoop-mapreduce-client-shuffle, hadoop-yarn-api, hadoop-yarn-server-applicationhistoryservice, hadoop-yarn-server-resourcemanager, hadoop-yarn-server-web-proxy, hive-common, hive-exec, hive-metastore, hms-lambda-func, hms-lambda-handler, hms-lambda-layer, hms-lambda-rnp, hms-root, hms-service-api, htrace-core, htrace-core4, jackson-annotations, jackson-core, jackson-databind, javax.jdo, jdk.tools, junit, license-maven-plugin, log4j-1.2-api, log4j-api, log4j-core, mariadb-java-client, maven-assembly-plugin, maven-compiler-plugin, maven-dependency-plugin, maven-shade-plugin, mockito-all, servlet-api, slf4j-api, zookeeper
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: hms-lambda-func/src/main/java/com/amazonaws/athena/hms/EmbeddedHiveMetaStoreClientFactory.java, hms-lambda-func/src/main/java/com/amazonaws/athena/hms/HiveMetaStoreLambdaFunc.java, hms-lambda-handler/src/main/java/com/amazonaws/athena/conf/Configuration.java, hms-lambda-handler/src/main/java/com/amazonaws/athena/hms/ApiNameHandlerProvider.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-athena-serverless-ehms-connector/blob/main/README.md
- README SHA: 3a3eedaf23f68773173346e880d7b634fbe147ba
- Manifests: pom.xml, hms-lambda-func/pom.xml, hms-lambda-handler/pom.xml, hms-lambda-layer/pom.xml, hms-lambda-rnp/pom.xml, hms-service-api/pom.xml
- Sampled source files: hms-lambda-func/src/main/java/com/amazonaws/athena/hms/EmbeddedHiveMetaStoreClientFactory.java, hms-lambda-func/src/main/java/com/amazonaws/athena/hms/HiveMetaStoreLambdaFunc.java, hms-lambda-handler/src/main/java/com/amazonaws/athena/conf/Configuration.java, hms-lambda-handler/src/main/java/com/amazonaws/athena/hms/ApiNameHandlerProvider.java
- Git tree state: captured
- Evidence fingerprint: ee12b17f2ba5831ec9268cf6ccceb00480a9577bd88f43026886b5602dfc4cab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
