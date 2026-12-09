# aws/aws-advanced-jdbc-wrapper

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-advanced-jdbc-wrapper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:17:13+00:00

## Project purpose

> [!NOTE] > 📊 **We want to hear from you — community survey is open** > > Help us get to know who's using the AWS Advanced JDBC Wrapper. The survey is a single GitHub Discussion with one question per comment. You answer by reacting with emojis — pick **all that apply**, multi-select is supported. > > - Takes about 3–5 minutes > - Covers usage, deployment topology, plugins, frameworks, and your experience > - Every reaction is visible to the community; total participants are counted from a single 👍 on the participation comment > > 👉 **Take the survey** >

## Why this project is used

The Amazon Web Services JDBC Driver has been redesigned as an advanced JDBC wrapper. This wrapper is complementary to and extends the functionality of an existing JDBC driver to help an application take advantage of the features of clustered databases such as Amazon Aurora.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, HTML, PLpgSQL, Kotlin, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: benchmarks/src/jmh/java/software/amazon/jdbc/benchmarks/ConnectionPluginManagerBenchmarks.java, benchmarks/src/jmh/java/software/amazon/jdbc/benchmarks/ConnectionUrlParserBenchmarks.java, benchmarks/src/jmh/java/software/amazon/jdbc/benchmarks/EfmContentionBenchmarks.java, benchmarks/src/jmh/java/software/amazon/jdbc/benchmarks/EfmSoakHarness.java

## Setup and usage

- Getting Started: For more information on how to download the AWS Advanced JDBC Wrapper, minimum requirements to use it,
- Getting Started: and how to integrate it within your project and with your JDBC driver of choice, please visit the
- Getting Started: Getting Started page.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-advanced-jdbc-wrapper/blob/main/README.md
- README SHA: a1dd7d67fc8a8af781b9bb01ee14cead9ebb09ed
- Manifests: build.gradle.kts, benchmarks/build.gradle.kts, buildSrc/build.gradle.kts, wrapper/build.gradle.kts, examples/AWSDriverExample/build.gradle.kts, examples/DBCPExample/build.gradle.kts
- Sampled source files: benchmarks/src/jmh/java/software/amazon/jdbc/benchmarks/ConnectionPluginManagerBenchmarks.java, benchmarks/src/jmh/java/software/amazon/jdbc/benchmarks/ConnectionUrlParserBenchmarks.java, benchmarks/src/jmh/java/software/amazon/jdbc/benchmarks/EfmContentionBenchmarks.java, benchmarks/src/jmh/java/software/amazon/jdbc/benchmarks/EfmSoakHarness.java
- Git tree state: captured
- Evidence fingerprint: 95e174e15d0b1a65fd2adf3ab6a7ca63b1c87ed4ccb09d10dd5bc6ece29e7470

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
