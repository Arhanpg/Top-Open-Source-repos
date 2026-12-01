# siemens/cmp-ra-component

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/cmp-ra-component
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:06:22+00:00

## Project purpose

The generic CMP component supports the implementation of Java applications that provide CMP Registration Authority (RA) and/or CMP client functions.

## Why this project is used

A CMP Registration Authority (RA) and CMP client core component

## Core features

- The generic RA and CMP client component implements the following CMP functions and features:: The generic RA and CMP client component implements the following CMP functions and features:
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- Build, parse, and process CMP messages and validate their contents.: Build, parse, and process CMP messages and validate their contents.
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- Validate, modify, and add CMP message protection,: Validate, modify, and add CMP message protection,
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- Support all CMP use cases (including ir, cr, p10cr, kur, rr, and: Support all CMP use cases (including ir, cr, p10cr, kur, rr, and
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- Support all general CMP features defined in Lightweight CMP Profile,: Support all general CMP features defined in Lightweight CMP Profile,
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- The component is usable in server contexts and in standalone applications.: The component is usable in server contexts and in standalone applications.
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- Use of the component is as simple as possible,: Use of the component is as simple as possible,
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- The component supports very flexible configuration,: The component supports very flexible configuration,
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- The component provides error reporting and logging: The component provides error reporting and logging
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- All messages are ASN.1 DER-encoded for maximal interoperability.: All messages are ASN.1 DER-encoded for maximal interoperability.
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- The component allows using any type of message transfer, such as HTTP(S).: The component allows using any type of message transfer, such as HTTP(S).
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- Message transfer supports also asynchronous delivery.: Message transfer supports also asynchronous delivery.
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- Java interface is based on Bouncy Castle (low-level CMP): Java interface is based on Bouncy Castle (low-level CMP)
  - Evidence: README.md#Basic features for use in PoCs, reference implementations, and in production
- The generic CMP RA component is **usable as a servlet**: The generic CMP RA component is **usable as a servlet**
  - Evidence: README.md#Advanced CMP RA features, in particular for productive use
- The configuration interface of the generic CMP component supports: The configuration interface of the generic CMP component supports
  - Evidence: README.md#Advanced CMP RA features, in particular for productive use

## Technology stack

- Languages: Java, PowerShell, Python, Batchfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: CmpRaComponent, bcpkix-jdk18on, bcprov-jdk18on, cyclonedx-maven-plugin, dependency-check-maven, jackson-databind, jackson-dataformat-yaml, jackson-datatype-jsr310, jacoco-maven-plugin, junit, maven-dependency-plugin, maven-gpg-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, nexus-staging-maven-plugin, plexus-utils, slf4j-simple, sonar-maven-plugin, spotless-maven-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/siemens/pki/cmpclientcomponent/configuration/ClientContext.java, src/main/java/com/siemens/pki/cmpclientcomponent/configuration/EnrollmentContext.java, src/main/java/com/siemens/pki/cmpclientcomponent/configuration/package-info.java, src/main/java/com/siemens/pki/cmpclientcomponent/configuration/RevocationContext.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/cmp-ra-component/blob/main/README.md
- README SHA: e14c1020cd3b294322f3492c06835aea801e8c5b
- Manifests: pom.xml
- Sampled source files: src/main/java/com/siemens/pki/cmpclientcomponent/configuration/ClientContext.java, src/main/java/com/siemens/pki/cmpclientcomponent/configuration/EnrollmentContext.java, src/main/java/com/siemens/pki/cmpclientcomponent/configuration/package-info.java, src/main/java/com/siemens/pki/cmpclientcomponent/configuration/RevocationContext.java
- Git tree state: captured
- Evidence fingerprint: 9edb8c3fc309170f2bfe0b1a5160d69976a9c99d92fe403740ad4dbbd15394da

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
