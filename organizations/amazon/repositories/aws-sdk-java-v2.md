# AWS SDK for Java 2.x — Java Clients for AWS Services

- **Company association:** Amazon / AWS
- **Upstream:** [aws/aws-sdk-java-v2](https://github.com/aws/aws-sdk-java-v2)
- **Default branch inspected:** `master`
- **Review status:** Manual README and Maven parent-POM review
- **License:** Apache-2.0
- **Evidence:** [README](https://github.com/aws/aws-sdk-java-v2/blob/master/README.md) · [Parent POM](https://github.com/aws/aws-sdk-java-v2/blob/master/pom.xml)

## What the repository is about

The AWS SDK for Java 2.x is the Java software development kit for calling AWS service APIs from Java applications. The README describes it as a rewrite of version 1 with capabilities including non-blocking I/O and pluggable HTTP implementations.

The repository is a multi-module SDK implementation covering shared core functionality, service clients, HTTP clients, code generation, utilities and tests.

## Why developers use it

Java applications use the SDK to call AWS services programmatically rather than constructing service requests by hand. Developers can include only the service modules they need, configure credentials and regions, and use service clients for operations such as working with S3, EC2 and DynamoDB.

## Core features documented upstream

1. **AWS service APIs:** Java clients for AWS infrastructure and application services.
2. **Asynchronous / non-blocking I/O:** the README identifies non-blocking I/O support in asynchronous clients as a v2 feature.
3. **Pluggable HTTP implementation:** applications can select or provide an HTTP implementation.
4. **Modular service dependencies:** developers can import individual Maven modules, such as EC2, S3 or DynamoDB, instead of the whole SDK.
5. **Bill of Materials (BOM):** a Maven BOM coordinates versions across SDK modules.
6. **Source build workflows:** the Maven wrapper supports full builds, a quick profile and focused builds of a service module with its dependencies.
7. **Samples and integration tests:** the README points to service-module integration tests and separate AWS SDK examples.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Primary language / runtime | Java; README minimum runtime Java 8+ |
| Build system | Maven multi-module project |
| Build wrapper | `./mvnw` / `./mvnw.cmd` |
| Packaging | Maven Central artifacts under `software.amazon.awssdk` |
| HTTP | Pluggable HTTP client abstraction; asynchronous/non-blocking client support |
| Manifest evidence | Root `pom.xml` lists modules for core, services, custom services, BOM, code generation, HTTP clients, utilities and tests |
| Selected dependency families in parent POM | Jackson, Netty, SLF4J, Log4j, JUnit, Mockito, JMH and AWS CRT |

The dependency families above are drawn from the inspected parent POM; they should not all be interpreted as mandatory runtime dependencies of every service module.

## Version and support considerations

The README directs users to the AWS SDK maintenance policy and version-support matrix. It also documents full support for Java LTS versions 8, 11, 17 and 21, while noting that newer Java features may not all be usable because the SDK maintains Java 8 compatibility.

Use the SDK's current documentation and version-support matrix when selecting a Java runtime or SDK release. This page does not independently verify AWS service-specific API support or release cadence.

## Practical fit

The SDK is appropriate for Java backend services, command-line utilities, automation tools and distributed applications that integrate with AWS services. Teams should prefer individual service modules when they only need a subset of the SDK surface.

## Review boundary

This brief is based on the upstream README and root Maven parent POM. It does not inspect every service module, run Maven builds or tests, or evaluate credential handling in a consuming application.

## Upstream references

- [Repository](https://github.com/aws/aws-sdk-java-v2)
- [README](https://github.com/aws/aws-sdk-java-v2/blob/master/README.md)
- [Parent POM](https://github.com/aws/aws-sdk-java-v2/blob/master/pom.xml)
- [Developer Guide](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/home.html)
