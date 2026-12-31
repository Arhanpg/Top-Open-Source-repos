# aws-samples/amazon-emr-with-juicefs

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-emr-with-juicefs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:17:06+00:00

## Project purpose

中文

## Why this project is used

This is a quick start of using JuiceFS as storage backend for Amazon EMR cluster.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, TypeScript, Java, Python, JavaScript, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-ec2, @aws-cdk/aws-emr, @aws-cdk/aws-iam, @aws-cdk/aws-s3, @aws-cdk/core, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, commons-cli, eslint, eslint-import-resolver-node, eslint-import-resolver-typescript, eslint-plugin-import, fs, hadoop-client, jest, junit, maven-compiler-plugin, maven-dependency-plugin, maven-jar-plugin, mockito-core, path-parse, tpcds-gen, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deployment/cdk-solution-helper/index.js, source/benchmark-sample/tpcds-gen/src/main/java/org/notmysock/tpcds/GenTable.java, source/lib/cdk-solution-stack.ts, source/lib/utils.ts

## Setup and usage

- Amazon EMR with JuiceFS QuickStart: This is a quick start of using JuiceFS as storage backend for Amazon EMR cluster. JuiceFS is a POSIX-compatible shared filesystem specifically designed to work in the cloud that is compatible with HDFS. JuiceFS can save 50%~70% cost comparing with self managed HDFS while achieving equivalent performance as self managed HDFS.
- Amazon EMR with JuiceFS QuickStart: This solutions also provide a TPC-DS benchmark sample to have a try. There's a benchmark-sample.zip file at your master node home directory of hadoop user.
- Amazon EMR with JuiceFS QuickStart: TPC-DS is published by the Transaction Performance Management Committee (TPC), the most well-known standardization organization for benchmarking data management systems. TPC-DS uses a multidimensional data model such as star and snowflake. It contains 7 fact tables and 17 latitude tables with an average of 18 columns per table. Its workload contain

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-emr-with-juicefs/blob/main/README.md
- README SHA: ad3ef2333f9390306db5f713256eee4ddf417448
- Manifests: source/package.json, deployment/cdk-solution-helper/package.json, source/benchmark-sample/tpcds-gen/Makefile, source/benchmark-sample/tpcds-gen/pom.xml
- Sampled source files: deployment/cdk-solution-helper/index.js, source/benchmark-sample/tpcds-gen/src/main/java/org/notmysock/tpcds/GenTable.java, source/lib/cdk-solution-stack.ts, source/lib/utils.ts
- Git tree state: captured
- Evidence fingerprint: cd587c8e52872f694071e0e4a1382357214c94347d750c7e7cc893785f565146

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
