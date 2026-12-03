# aws/amazon-inspector-container-image-scanner-teamcity-plugin

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-inspector-container-image-scanner-teamcity-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:22:20+00:00

## Project purpose

This plugin gives you the ability to add Amazon Inspector vulnerability scans to your pipeline. These scans produce detailed reports at the end of your build so you can investigate and remediate risk before deployment. These scans can also be configured to pass or fail pipeline executions based on the number and severity of vulnerabilities detected.

## Why this project is used

This plugin gives you the ability to add Amazon Inspector vulnerability scans to your pipeline. These scans produce detailed reports at the end of your build so you can investigate and remediate risk before deployment. These scans can also be configured to pass or fail pipeline executions based on the number and severity of vulnerabilities detected.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: *, agent-api, amazon-inspector-image-scanner, amazon-inspector-image-scanner-agent, amazon-inspector-image-scanner-common, amazon-inspector-image-scanner-server, apache-client, aspectjweaver, aws-json-protocol, bom, build, commons-codec, gson, inspectorscan, javax.annotation-api, junit, license-maven-plugin, lombok, maven-assembly-plugin, maven-compiler-plugin, maven-resources-plugin, mockito-core, opencsv, replacer, server-api, server-web-api, sts, teamcity-sdk-maven-plugin, tests-support
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: amazon-inspector-image-scanner/amazon-inspector-image-scanner-agent/src/main/java/com/amazon/inspector/teamcity/AbstractBuildProcessAdapter.java, amazon-inspector-image-scanner/amazon-inspector-image-scanner-agent/src/main/java/com/amazon/inspector/teamcity/AbstractBuildRunner.java, amazon-inspector-image-scanner/amazon-inspector-image-scanner-agent/src/main/java/com/amazon/inspector/teamcity/csvconversion/CsvConverter.java, amazon-inspector-image-scanner/amazon-inspector-image-scanner-agent/src/main/java/com/amazon/inspector/teamcity/csvconversion/CsvData.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-inspector-container-image-scanner-teamcity-plugin/blob/main/README.md
- README SHA: d33cc1e1ff58e15e45bb23fcf41dd77749263b67
- Manifests: amazon-inspector-image-scanner/pom.xml, amazon-inspector-image-scanner/amazon-inspector-image-scanner-agent/pom.xml, amazon-inspector-image-scanner/amazon-inspector-image-scanner-common/pom.xml, amazon-inspector-image-scanner/amazon-inspector-image-scanner-server/pom.xml, amazon-inspector-image-scanner/build/pom.xml
- Sampled source files: amazon-inspector-image-scanner/amazon-inspector-image-scanner-agent/src/main/java/com/amazon/inspector/teamcity/AbstractBuildProcessAdapter.java, amazon-inspector-image-scanner/amazon-inspector-image-scanner-agent/src/main/java/com/amazon/inspector/teamcity/AbstractBuildRunner.java, amazon-inspector-image-scanner/amazon-inspector-image-scanner-agent/src/main/java/com/amazon/inspector/teamcity/csvconversion/CsvConverter.java, amazon-inspector-image-scanner/amazon-inspector-image-scanner-agent/src/main/java/com/amazon/inspector/teamcity/csvconversion/CsvData.java
- Git tree state: captured
- Evidence fingerprint: 0a86343ea3f87fbb85ed580a2906fd7c4ccc56fbc1f026f9f69579453b34a017

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
