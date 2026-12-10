# awslabs/amazon-kinesis-producer

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-kinesis-producer
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:06:59+00:00

## Project purpose

>[!Important] > ### KPL 1.1.0 adds support for service-managed partition keys > KPL 1.1.0 adds support for Service-Managed Partition Keys, a Kinesis Data Streams feature you opt-into and enable by setting a stream's RecordDistributionStrategy to AUTO. With it enabled, the service assigns each record to a shard. KPL aggregation is not supported on these streams. Sending aggregated records to a stream using service-managed partition keys can cause records to be silently dropped by KCL consumers during deaggregation, with no error surfaced by the producer or consumer. If you use this feature, grant kinesis:DescribeStreamSummary to the identity KPL uses, or set setRecordDistributionStrategyDefault to AUTO, so KPL does not aggregate for them. By default, setRecordDistributionStrategyDefault is UNSET, which allows backward compatibility for customers simply upgrading their KPL version without 

## Why this project is used

Amazon Kinesis Producer Library

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Java, CMake, Shell, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-kinesis-client, amazon-kinesis-producer, amazon-kinesis-producer-sample, auth, aws-java-sdk-sts, cloudwatch, commons-io, commons-lang3, guava, hibernate-validator, hibernate-validator-annotation-processor, jackson-core, jackson-databind, javax.el, javax.el-api, junit, logback-classic, lombok, maven-compiler-plugin, maven-javadoc-plugin, maven-shade-plugin, maven-source-plugin, mockito-core, mockserver-netty-no-dependencies, os-maven-plugin, protobuf-java, protobuf-maven-plugin, schema-registry-serde, slf4j-api, slf4j-simple, sts, validation-api
- Build/package tools: CMake configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws/kinesis/core/aggregator.h, aws/kinesis/core/attempt.h, aws/kinesis/core/collector.h, aws/kinesis/core/configuration.h

## Setup and usage

No setup information established.

## Limitations and caveats

- Supported Platforms and Languages: The KPL is written in C++ and runs as a child process to the main user process. Precompiled native binaries are bundled with the Java release and are managed by the Java wrapper.
- Supported Platforms and Languages: The Java package should run without the need to install any additional native libraries on the following operating systems:
- Supported Platforms and Languages: + Linux distributions with glibc 2.9 or later
- Supported Platforms and Languages: + Apple OS X 10.13 and later
- Supported Platforms and Languages: Note the release is 64-bit only.
- Supported Platforms and Languages: [kinesis-developer-guide]: http://docs.aws.amazon.com/kinesis/latest/dev/introduction.html
- Supported Platforms and Languages: [amazon-kinesis]: http://aws.amazon.com/kinesis
- Supported Platforms and Languages: [amazon-kpl-docs]: http://docs.aws.amazon.com/kinesis/latest/dev/developing-producers-with-kpl.html

## Evidence and provenance

- README: https://github.com/awslabs/amazon-kinesis-producer/blob/master/README.md
- README SHA: 95170e701e9a707df403e78f0913f73427db6fa2
- Manifests: CMakeLists.txt, java/amazon-kinesis-producer-sample/pom.xml, java/amazon-kinesis-producer/pom.xml
- Sampled source files: aws/kinesis/core/aggregator.h, aws/kinesis/core/attempt.h, aws/kinesis/core/collector.h, aws/kinesis/core/configuration.h
- Git tree state: captured
- Evidence fingerprint: 9c3216f0c5864d4780b3d15649114d084d9e76de8aaac4b66a112eb12d6d422b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
