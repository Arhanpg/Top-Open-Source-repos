# awslabs/aws-java-nio-spi-for-s3

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-java-nio-spi-for-s3
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:10:04+00:00

## Project purpose

A Java NIO.2 service provider for S3, allowing Java NIO operations to be performed on paths using the s3 scheme. This package implements the service provider interface (SPI) defined for Java NIO.2 in JDK 1.7 providing "plug-in" non-blocking access to S3 objects for Java applications using Java NIO.2 for file access. Using this package allows Java applications to access S3 without having to modify or recompile the application. You also avoid having to set up any kind of FUSE mount.

## Why this project is used

A Java NIO.2 service provider for Amazon S3

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/integrationTest/java/software/amazon/nio/spi/s3/Containers.java, src/integrationTest/java/software/amazon/nio/spi/s3/FileChannelOpenTest.java, src/integrationTest/java/software/amazon/nio/spi/s3/FilesCopyTest.java, src/integrationTest/java/software/amazon/nio/spi/s3/FilesDirectoryStreamTest.java

## Setup and usage

- Example usage: Assuming that myExecutableJar is a Java application that has been built to read from java.nio.file.Paths and
- Example usage: this library has been exposed by one of the mechanisms above then S3 URIs may be used to identify inputs. For example:
- Example usage: java -jar myExecutableJar --input s3://some-bucket/input/file
- Example usage: java -jar myExecutableJar --input s3x://my-s3-service:9000/some-bucket/input/file
- Example usage: If this library is exposed as an extension (see above), then no code changes or recompilation of myExecutable are
- Example usage: Several examples are included in the examples module. In most cases it is sufficient to use Java Path objects constructed
- Example usage: with a URI representing s3:// URI. Constructing Paths with Strings (as opposed to URIs) will normally default
- Example usage: to the local filesystems NIO provider rather than this provider so use of URIs should always be preferred over Strings

## Limitations and caveats

- Java compatibility: | Library version | Java |
- Java compatibility: |-----------------|--------|
- Java compatibility: | \>= 2.x.x | \>= 11 |
- Java compatibility: Versions 1.2.2 until 2.x.x are compatible with java 8 and above,
- Java compatibility: but will need to exclude logback dependency if using with java 8:
- Java compatibility: implementation("software.amazon.nio.s3:aws-java-nio-spi-for-s3:1.2.2") {
- Java compatibility: exclude group: 'ch.qos.logback', module: 'logback-core'
- Java compatibility: exclude group: 'ch.qos.logback', module: 'logback-classic'

## Evidence and provenance

- README: https://github.com/awslabs/aws-java-nio-spi-for-s3/blob/main/README.md
- README SHA: 18a511482a1814f2d013653a2428977007f48b74
- Manifests: build.gradle, src/examples/Dockerfile
- Sampled source files: src/integrationTest/java/software/amazon/nio/spi/s3/Containers.java, src/integrationTest/java/software/amazon/nio/spi/s3/FileChannelOpenTest.java, src/integrationTest/java/software/amazon/nio/spi/s3/FilesCopyTest.java, src/integrationTest/java/software/amazon/nio/spi/s3/FilesDirectoryStreamTest.java
- Git tree state: captured
- Evidence fingerprint: 959b883620deb935813bf4bcb6ef8726a47a4ba1e40eae7408c3b693ce98a59c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
