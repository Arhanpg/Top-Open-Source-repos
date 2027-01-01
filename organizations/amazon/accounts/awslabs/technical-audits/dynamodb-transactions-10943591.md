# awslabs/dynamodb-transactions

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/dynamodb-transactions
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:38:44+00:00

## Project purpose

**_[IMPORTANT]_ Since November 2018, DynamoDB offers transactional APIs, simplifying the developer experience of making coordinated, all-or-nothing changes to multiple items both within and across tables. DynamoDB Transactions provide atomicity, consistency, isolation, and durability (ACID) in DynamoDB, enabling you to maintain data correctness in your applications more easily. We strongly recommend all developers to use DynamoDB’s built-in, servers-side transactions instead of this client-side library. To learn more about DynamoDB Transactions, see https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html.**

## Why this project is used

**_[IMPORTANT]_ Since November 2018, DynamoDB offers transactional APIs, simplifying the developer experience of making coordinated, all-or-nothing changes to multiple items both within and across tables. DynamoDB Transactions provide atomicity, consistency, isolation, and durability (ACID) in DynamoDB, enabling you to maintain data correctness in your applications more easily. We strongly recommend all developers to use DynamoDB’s built-in, servers-side transactions instead of this client-side library. To learn more about DynamoDB Transactions, see https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html.**

## Core features

- **Atomic writes:** Write operations to multiple items are either all go through, or none go through.: **Atomic writes:** Write operations to multiple items are either all go through, or none go through.
  - Evidence: README.md#Features
- **Isolated reads:** Read operations to multiple items are not interfered with by other transactions.: **Isolated reads:** Read operations to multiple items are not interfered with by other transactions.
  - Evidence: README.md#Features
- **Sweepers:** In-flight transaction state is stored in a separate table, and convenience methods are provided to "sweep" this table for "stuck" transactions.: **Sweepers:** In-flight transaction state is stored in a separate table, and convenience methods are provided to "sweep" this table for "stuck" transactions.
  - Evidence: README.md#Features
- **Easy to use:** Mimics the Amazon DynamoDB API by using the request and response objects from the low-level APIs, including PutItem, UpdateItem, DeleteItem, an: **Easy to use:** Mimics the Amazon DynamoDB API by using the request and response objects from the low-level APIs, including PutItem, UpdateItem, DeleteItem, and GetItem.
  - Evidence: README.md#Features
- **Table helpers:** Includes useful methods for creating tables such as and waiting for them to become ACTIVE.: **Table helpers:** Includes useful methods for creating tables such as and waiting for them to become ACTIVE.
  - Evidence: README.md#Features

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-dynamodb-transactions, amazon-dynamodb-transactions-examples, amazon-dynamodb-transactions-integration, aws-java-sdk, junit, maven-compiler-plugin, mockito-core
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/services/dynamodbv2/transactions/exceptions/DuplicateRequestException.java, src/main/java/com/amazonaws/services/dynamodbv2/transactions/exceptions/InvalidRequestException.java, src/main/java/com/amazonaws/services/dynamodbv2/transactions/exceptions/ItemNotLockedException.java, src/main/java/com/amazonaws/services/dynamodbv2/transactions/exceptions/TransactionAssertionException.java

## Setup and usage

- Getting Started: 1. **Sign up for AWS** - Before you begin, you need an AWS account. Please see the [AWS Account and Credentials][docs-signup] section of the developer guide for information about how to create an AWS account and retrieve your AWS credentials.
- Getting Started: 1. **Minimum requirements** - To run the SDK you will need **Java 1.6+**. For more information about the requirements and optimum settings for the SDK, please see the [Java Development Environment][docs-signup] section of the developer guide.
- Getting Started: 1. **Install the Amazon DynamoDB Transactions Library** - Using ***Maven*** is the recommended way to install the Amazon DynamoDB Transactions Library and its dependencies, including the AWS SDK for Java. To download the code from GitHub, simply clone the repository by typing: git clone https://github.com/awslabs/dynamodb-transactions, and run the 
- Getting Started: 1. **Run the examples** - The included *TransactionExamples* automatically creates the necessary transactions tables, an example table for data and executes several operations with transactions. You can run the examples using Maven by:
- Getting Started: 1. Ensure you have already built the library using Maven (see "Building From Source" below)
- Getting Started: 2. Change into the *examples* directory of the project
- Getting Started: 2. Add your AWS Credentials to the file: *src/main/resources/com/amazonaws/services/dynamodbv2/transactions/examples/AwsCredentials.properties*
- Getting Started: 3. Compile the subproject by typing: mvn clean install

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/dynamodb-transactions/blob/master/README.md
- README SHA: 3579f5c04a7c2d5ed707b9a460a1b71b7c654753
- Manifests: pom.xml, examples/pom.xml, integration/pom.xml
- Sampled source files: src/main/java/com/amazonaws/services/dynamodbv2/transactions/exceptions/DuplicateRequestException.java, src/main/java/com/amazonaws/services/dynamodbv2/transactions/exceptions/InvalidRequestException.java, src/main/java/com/amazonaws/services/dynamodbv2/transactions/exceptions/ItemNotLockedException.java, src/main/java/com/amazonaws/services/dynamodbv2/transactions/exceptions/TransactionAssertionException.java
- Git tree state: captured
- Evidence fingerprint: b88fac89a6c927d58f394164d448ebd204b520cf0b6469f237281c2afbb65041

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
