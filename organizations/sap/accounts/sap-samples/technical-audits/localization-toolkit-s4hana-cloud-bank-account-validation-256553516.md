# SAP-samples/localization-toolkit-s4hana-cloud-bank-account-validation

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/localization-toolkit-s4hana-cloud-bank-account-validation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:39:16+00:00

## Project purpose

The List of VAT payers is an electronic register of registered taxpayers, their tax numbers (NIPs) and bank accounts. In some Polish business scenarios, a payer can only transfer funds to a white-listed bank account of the payee.

## Why this project is used

A Java program is provided to download and extract the white list of the encoded bank account/tax number pairs from Polish authorities. It also provides a service to check if a requested pair is included in the downloaded list.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: commons-codec, commons-compress, jackson-annotations, jackson-core, jackson-databind, jackson-dataformat-yaml, jackson-datatype-jdk8, jackson-datatype-jsr310, jakarta.inject-api, spring-boot-maven-plugin, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-tomcat, spring-boot-starter-web, whitelist, xz
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/sap/poland/whitelist/controllers/BadRequestException.java, src/main/java/com/sap/poland/whitelist/controllers/DefaultController.java, src/main/java/com/sap/poland/whitelist/controllers/NotAuthorizedException.java, src/main/java/com/sap/poland/whitelist/controllers/NotFoundException.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/localization-toolkit-s4hana-cloud-bank-account-validation/blob/main/README.md
- README SHA: c9467ad38d177c2777a284c1c0c7c7801c54b9fd
- Manifests: pom.xml
- Sampled source files: src/main/java/com/sap/poland/whitelist/controllers/BadRequestException.java, src/main/java/com/sap/poland/whitelist/controllers/DefaultController.java, src/main/java/com/sap/poland/whitelist/controllers/NotAuthorizedException.java, src/main/java/com/sap/poland/whitelist/controllers/NotFoundException.java
- Git tree state: captured
- Evidence fingerprint: 36eaab515c4a3a48d72852ea12b00b374dd185faee8660acdf96680edcbb3d4a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
