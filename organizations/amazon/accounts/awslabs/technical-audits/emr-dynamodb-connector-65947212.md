# awslabs/emr-dynamodb-connector

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/emr-dynamodb-connector
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:38:56+00:00

## Project purpose

**Access data stored in Amazon DynamoDB with Apache Hadoop, Apache Hive, and Apache Spark**

## Why this project is used

Implementations of open source Apache Hadoop/Hive interfaces which allow for ingesting data from Amazon DynamoDB

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: apache-client, bom, commons-lang3, dynamodb, emr-dynamodb-connector, emr-dynamodb-hadoop, emr-dynamodb-hive, emr-dynamodb-tools, git-commit-id-plugin, gson, guava, hadoop-common, hadoop-hdfs, hadoop-mapreduce-client-app, hadoop-mapreduce-client-core, hadoop-mapreduce-client-hs, hadoop-mapreduce-client-jobclient, hadoop-yarn-server-tests, hamcrest-all, hive-exec, hive-metastore, hive-service, httpclient, httpcore, jackson-databind, joda-time, junit, maven-assembly-plugin, maven-checkstyle-plugin, maven-compiler-plugin, maven-gpg-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, mockito-inline, nexus-staging-maven-plugin, shims, shims-common, shims-loader
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: emr-dynamodb-hadoop/src/main/java/org/apache/hadoop/dynamodb/AttributeValueDeserializer.java, emr-dynamodb-hadoop/src/main/java/org/apache/hadoop/dynamodb/AttributeValueSerializer.java, emr-dynamodb-hadoop/src/main/java/org/apache/hadoop/dynamodb/CredentialPairName.java, emr-dynamodb-hadoop/src/main/java/org/apache/hadoop/dynamodb/DynamoDBClient.java

## Setup and usage

- Export usage: java -cp target/emr-dynamodb-tools-4.2.0-SNAPSHOT.jar org.apache.hadoop.dynamodb.tools.DynamoDBExport /where/output/should/go my-dynamo-table-name
- Import usage: java -cp target/emr-dynamodb-tools-4.2.0-SNAPSHOT.jar org.apache.hadoop.dynamodb.tools.DynamoDBImport /where/input/data/is my-dynamo-table-name

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/emr-dynamodb-connector/blob/master/README.md
- README SHA: 9ae98bf87cee8388ff086e0a11e97ba4001af20e
- Manifests: pom.xml, emr-dynamodb-hadoop/pom.xml, emr-dynamodb-hive/pom.xml, emr-dynamodb-tools/pom.xml, shims/pom.xml, shims/common/pom.xml
- Sampled source files: emr-dynamodb-hadoop/src/main/java/org/apache/hadoop/dynamodb/AttributeValueDeserializer.java, emr-dynamodb-hadoop/src/main/java/org/apache/hadoop/dynamodb/AttributeValueSerializer.java, emr-dynamodb-hadoop/src/main/java/org/apache/hadoop/dynamodb/CredentialPairName.java, emr-dynamodb-hadoop/src/main/java/org/apache/hadoop/dynamodb/DynamoDBClient.java
- Git tree state: captured
- Evidence fingerprint: 4d42f1d44bd49f4c94d909e95e21d6364580d0a1bcd9da9aa0bc9f06189f83e7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
