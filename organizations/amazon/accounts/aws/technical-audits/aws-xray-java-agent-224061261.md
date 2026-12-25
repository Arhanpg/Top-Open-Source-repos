# aws/aws-xray-java-agent

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-xray-java-agent
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:09:48+00:00

## Project purpose

The AWS X-Ray Java Agent is a drop-in solution that enables the propagation of X-Ray traces within your Java web applications and servlet-based microservices. This includes automatic tracing for supported frameworks and libraries, including Spring, the AWS SDK, Apache HTTP clients, and JDBC-based SQL queries. The agent enables you to use the X-Ray SDK out of box, and requires no code changes to enable the basic propagation of traces. See the chart below for the current feature parity between the AWS X-Ray SDK and the AWS X-Ray Java Agent.

## Why this project is used

The official AWS X-Ray Auto Instrumentation Agent for Java.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws-xray-agent-benchmark/src/jmh/java/com/amazonaws/xray/agent/benchmark/AwsSdkBenchmark.java, aws-xray-agent-benchmark/src/jmh/java/com/amazonaws/xray/agent/benchmark/HttpDownstreamBenchmark.java, aws-xray-agent-benchmark/src/jmh/java/com/amazonaws/xray/agent/benchmark/ServletBenchmark.java, aws-xray-agent-benchmark/src/jmh/java/com/amazonaws/xray/agent/benchmark/source/StatementImpl.java

## Setup and usage

- Installation: You can download the latest version of the X-Ray Agent here,
- Installation: or you can browse the releases to download earlier versions.
- Installation: Alternatively, you can download the agent from Maven Central by adding a dependency on it. This approach is
- Installation: not recommended because you will be responsible for assembling all the JARs into the required file structure.
- Installation: To depend on the agent from your project, just add these dependencies:
- Installation: software.amazon.disco
- Installation: software.amazon.disco
- Installation: software.amazon.disco

## Limitations and caveats

- Compatibility Chart: | *Feature* | *X-Ray SDK* | *X-Ray Agent* |
- Compatibility Chart: | ----------- | ----------- | ----------- |
- Compatibility Chart: | AWS SDK V1 Instrumentation (Confirmed on 1.11.x) | ✔ | ✔ |
- Compatibility Chart: | AWS SDK V2 Instrumentation | ✔ | ✔ |
- Compatibility Chart: | Centralized Sampling | ✔ | ✔ |
- Compatibility Chart: | Automatic Multi-threaded Support | ❌ | ✔ |
- Compatibility Chart: | Custom manual instrumentation | ✔ | ✔ |
- Compatibility Chart: | SQL Queries | ✔ | ✔ |

## Evidence and provenance

- README: https://github.com/aws/aws-xray-java-agent/blob/main/README.md
- README SHA: 016f9d69b5a2093c12a20044a714b7f683bce426
- Manifests: build.gradle.kts, aws-xray-agent-benchmark/build.gradle.kts, aws-xray-agent-plugin/build.gradle.kts, aws-xray-agent/build.gradle.kts
- Sampled source files: aws-xray-agent-benchmark/src/jmh/java/com/amazonaws/xray/agent/benchmark/AwsSdkBenchmark.java, aws-xray-agent-benchmark/src/jmh/java/com/amazonaws/xray/agent/benchmark/HttpDownstreamBenchmark.java, aws-xray-agent-benchmark/src/jmh/java/com/amazonaws/xray/agent/benchmark/ServletBenchmark.java, aws-xray-agent-benchmark/src/jmh/java/com/amazonaws/xray/agent/benchmark/source/StatementImpl.java
- Git tree state: captured
- Evidence fingerprint: 4240daa31af2c2531aa72f84c73d40200af41a459bf5decf52618874ff0a87ae

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
