# aws/aws-dynamodb-encryption-java

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-dynamodb-encryption-java
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:35:08+00:00

## Project purpose

📣 Note: Version 3.x of this library is available, and has been renamed to the AWS Database Encryption SDK. See the AWS Database Encryption SDK 3.x section for more information.

## Why this project is used

Amazon DynamoDB Encryption Client for Java

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: DynamoDBLocal, aws-dynamodb-encryption-java, aws-java-sdk-bom, aws-java-sdk-dynamodb, aws-java-sdk-kms, bcprov-ext-jdk15on, central-publishing-maven-plugin, checkstyle, dynamodbencryptionclient-pom, dynamodbencryptionclient-sdk1examples, fmt-maven-plugin, hamcrest-all, jackson-annotations, jackson-core, jacoco-maven-plugin, junit, libsqlite4java-linux-amd64, libsqlite4java-osx, maven-checkstyle-plugin, maven-compiler-plugin, maven-dependency-plugin, maven-deploy-plugin, maven-failsafe-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-jxr-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, mockito-inline, multithreadedtc, quicktheories, sqlite4java, sqlite4java-win32-x64, testng
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/AttributeEncryptor.java, sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/encryption/DelegatedKey.java, sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/encryption/DoNotEncrypt.java, sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/encryption/DoNotTouch.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Known Limitations: 1. During retrieval of an item, all the attributes of the item that have been involved for encryption or signing must also be included for signature verification. Otherwise, the signature would fail to verify.
- Known Limitations: [attrencryptor]: sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/AttributeEncryptor.java
- Known Limitations: [createtable]: https://github.com/aws/aws-sdk-java/blob/master/src/samples/AmazonDynamoDBDocumentAPI/quick-start/com/amazonaws/services/dynamodbv2/document/quickstart/A_CreateTableTest.java
- Known Limitations: [ddb]: http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html
- Known Limitations: [ddbencryptor]: sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/encryption/DynamoDBEncryptor.java
- Known Limitations: [ddbmapper]: http://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/dynamodbv2/datamodeling/DynamoDBMapper.html
- Known Limitations: [donotencrypt]: sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/encryption/DoNotEncrypt.java
- Known Limitations: [donottouch]: sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/encryption/DoNotTouch.java

## Evidence and provenance

- README: https://github.com/aws/aws-dynamodb-encryption-java/blob/master/README.md
- README SHA: 324166e519d94cab311af7c7c224eada97b5155f
- Manifests: pom.xml, examples/pom.xml, sdk1/pom.xml
- Sampled source files: sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/AttributeEncryptor.java, sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/encryption/DelegatedKey.java, sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/encryption/DoNotEncrypt.java, sdk1/src/main/java/com/amazonaws/services/dynamodbv2/datamodeling/encryption/DoNotTouch.java
- Git tree state: captured
- Evidence fingerprint: f4eaa7e7823e31669f227e26f54e07147b186673edc1994816dfc0f2457923b2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
