# aws/amazon-inspector-container-image-scanner-jenkins-plugin

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-inspector-container-image-scanner-jenkins-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:30:07+00:00

## Project purpose

Amazon Inspector is a vulnerability management service offered by AWS that scans container images for both operating system and programming language package vulnerabilities based on CVEs. For more information on Amazon Inspector’s CI/CD integration see Integrating Amazon Inspector scans into your CI/CD pipeline.

## Why this project is used

Amazon Inspector is a vulnerability management service offered by AWS that scans container images for both operating system and programming language package vulnerabilities based on CVEs. For more information on Amazon Inspector’s CI/CD integration see Integrating Amazon Inspector scans into your CI/CD pipeline.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-inspector-image-scanner, apache-client, apache5-client, aws-credentials, aws-java-sdk2-core, aws-json-protocol, bom, bom-2.541.x, commons-beanutils, commons-codec, commons-lang3, commons-lang3-api, commons-logging, commons-text, commons-text-api, credentials, error_prone_annotations, gson-api, httpclient, httpcore, inspectorscan, jackson2-api, javax-activation-api, javax.annotation-api, lombok, maven-resources-plugin, maven-surefire-plugin, mockito-core, netty-nio-client, oidc-provider, opencsv, plain-credentials, plugin, sts, utils
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazon/inspector/jenkins/amazoninspectorbuildstep/AmazonInspectorBuilder.java, src/main/java/com/amazon/inspector/jenkins/amazoninspectorbuildstep/csvconversion/CsvConverter.java, src/main/java/com/amazon/inspector/jenkins/amazoninspectorbuildstep/csvconversion/CsvData.java, src/main/java/com/amazon/inspector/jenkins/amazoninspectorbuildstep/exception/MalformedScanOutputException.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-inspector-container-image-scanner-jenkins-plugin/blob/main/README.md
- README SHA: 64ad2dcad2ebc6a243a2e0e9a81ce83bd2f78f9e
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazon/inspector/jenkins/amazoninspectorbuildstep/AmazonInspectorBuilder.java, src/main/java/com/amazon/inspector/jenkins/amazoninspectorbuildstep/csvconversion/CsvConverter.java, src/main/java/com/amazon/inspector/jenkins/amazoninspectorbuildstep/csvconversion/CsvData.java, src/main/java/com/amazon/inspector/jenkins/amazoninspectorbuildstep/exception/MalformedScanOutputException.java
- Git tree state: captured
- Evidence fingerprint: 911a2f4491d37cdc6c179de3b1a4b0066b568cc8fa37caed56904b73af9d9034

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
