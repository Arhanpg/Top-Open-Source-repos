# aws/amazon-keyspaces-cql-to-cfn-converter

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-keyspaces-cql-to-cfn-converter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:34:32+00:00

## Project purpose

The current version is 1.0.0. Please see the changelog for details on version history.

## Why this project is used

Command-line tool for converting Apache Cassandra Query Language (CQL) scripts to AWS CloudFormation (CFN) templates, so Amazon Keyspaces (for Apache Cassandra) schema can be easily managed in AWS CloudFormation stacks.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Kotlin, GAP
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/kotlin/software/aws/mcs/cql2cfn/cfn/CfnTemplateGenerator.kt, src/main/kotlin/software/aws/mcs/cql2cfn/cfn/CreateKeyspaceHandler.kt, src/main/kotlin/software/aws/mcs/cql2cfn/cfn/CreateTableHandler.kt, src/main/kotlin/software/aws/mcs/cql2cfn/cfn/StatementHandler.kt

## Setup and usage

- Example Usage: Given a CQL script named my_cql_script.cql
- Example Usage: CREATE KEYSPACE my_keyspace WITH replication = {'class': 'SingleRegionStrategy'};
- Example Usage: CREATE TABLE my_table (pk int PRIMARY KEY);
- Example Usage: run the tool by executing
- Example Usage: $ cql2cfn my_cql_script.cql my_cfn_template.json
- Example Usage: this will produce a CFN template named my_cfn_template.json
- Example Usage: "Type": "AWS::Cassandra::Keyspace",
- Example Usage: "KeyspaceName": "my_keyspace"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-keyspaces-cql-to-cfn-converter/blob/main/README.md
- README SHA: 840d37cc7f3ef5c91942b60b153cf1808feb88be
- Manifests: build.gradle.kts
- Sampled source files: src/main/kotlin/software/aws/mcs/cql2cfn/cfn/CfnTemplateGenerator.kt, src/main/kotlin/software/aws/mcs/cql2cfn/cfn/CreateKeyspaceHandler.kt, src/main/kotlin/software/aws/mcs/cql2cfn/cfn/CreateTableHandler.kt, src/main/kotlin/software/aws/mcs/cql2cfn/cfn/StatementHandler.kt
- Git tree state: captured
- Evidence fingerprint: 7dff5ce6d3d62d6bd8f95d874906a42e09d61a6061cf4c2ef3950fef2629ce0d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
