# awslabs/amazon-kinesis-client-python

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-kinesis-client-python
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:27:44+00:00

## Project purpose

This package provides an interface to the Amazon Kinesis Client Library (KCL) MultiLangDaemon, which is part of the [Amazon KCL for Java][kinesis-github]. Developers can use the [Amazon KCL][amazon-kcl] to build distributed applications that process streaming data reliably at scale. The [Amazon KCL][amazon-kcl] takes care of many of the complex tasks associated with distributed computing, such as load-balancing across multiple instances, responding to instance failures, checkpointing processed records, and reacting to changes in stream volume. This interface manages the interaction with the MultiLangDaemon so that developers can focus on implementing their record processor executable. A record processor executable typically looks something like:

## Why this project is used

Amazon Kinesis Client Library for Python

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-kinesis-client, amazon-kinesis-client-multilang, animal-sniffer-annotations, annotations, apache-client, argparse, arns, auth, aws-cbor-protocol, aws-core, aws-java-sdk-sts, aws-json-protocol, aws-query-protocol, boto3, checker-qual, checksums, checksums-spi, cloudwatch, commons-beanutils, commons-codec, commons-collections, commons-collections4, commons-io, commons-lang3, commons-logging, dynamodb, dynamodb-enhanced, dynamodb-lock-client, endpoints-spi, error_prone_annotations, eventstream, flow, guava, http-auth, http-auth-aws, http-auth-aws-eventstream, http-auth-spi, http-client-spi, httpclient, httpcore, identity-spi, ion-java, j2objc-annotations, jackson-annotations, jackson-core, jackson-databind, jackson-dataformat-cbor, jcommander, joda-time, json-utils, jsr305, kinesis, logback-classic, logback-core, metrics-spi, netty-buffer, netty-codec, netty-codec-base, netty-codec-http, netty-codec-http2, netty-common, netty-handler, netty-nio-client, netty-reactive-streams, netty-reactive-streams-http, netty-resolver, netty-transport, netty-transport-native-epoll, netty-transport-native-unix-common, opentelemetry-api, opentelemetry-common, opentelemetry-context, profiles, protobuf-java, protocol-core, reactive-streams, regions, retries, retries-spi, rxjava, schema-registry-serde, sdk-core, slf4j-api, smithy-rpcv2-protocol, sts, third-party-jackson-core, third-party-jackson-dataformat-cbor, utils, utils-lite
- Build/package tools: Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/scripts/clean_up_stream_table.sh, .github/scripts/create_stream.sh, .github/scripts/manipulate_properties.sh, .github/scripts/put_words_to_stream.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-kinesis-client-python/blob/master/README.md
- README SHA: 62a3880ce61327441c625c72f4bbe1c7c7dbb24c
- Manifests: pom.xml, requirements.txt, setup.py, docs/Makefile
- Sampled source files: .github/scripts/clean_up_stream_table.sh, .github/scripts/create_stream.sh, .github/scripts/manipulate_properties.sh, .github/scripts/put_words_to_stream.sh
- Git tree state: captured
- Evidence fingerprint: ff94132f6807fe82658fc6de2b821888f983a67df2a1448e339fb085b7130221

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
