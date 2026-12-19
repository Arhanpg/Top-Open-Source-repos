# awslabs/aws-codebuild-jenkins-plugin

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-codebuild-jenkins-plugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:26:29+00:00

## Project purpose

The AWS CodeBuild plugin for Jenkins provides a build step for your Jenkins project.

## Why this project is used

AWS CodeBuild integration as a Jenkins build step.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-codebuild, aws-java-sdk, cloudbees-folder, credentials, ion-java, jackson-databind, jacoco-maven-plugin, joda-time, lombok, maven-compiler-plugin, maven-hpi-plugin, maven-release-plugin, mockito-core, objenesis, plugin, powermock-api-mockito2, powermock-module-junit4, script-security, spotbugs-maven-plugin, workflow-step-api, zip4j
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/AWSClientFactory.java, src/main/java/CloudWatchMonitor.java, src/main/java/CodeBuildAction.java, src/main/java/CodeBuildClientRetryCondition.java

## Setup and usage

- Plugin Installation: If you already have a Jenkins setup and would like to only install the AWS CodeBuild plugin, then the recommended approach would be to search for "AWS CodeBuild" in the Plugin Manager on your Jenkins instance.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-codebuild-jenkins-plugin/blob/master/README.md
- README SHA: 686a7bffe8c34b51a232fd595cd9e31380abe67f
- Manifests: pom.xml
- Sampled source files: src/main/java/AWSClientFactory.java, src/main/java/CloudWatchMonitor.java, src/main/java/CodeBuildAction.java, src/main/java/CodeBuildClientRetryCondition.java
- Git tree state: captured
- Evidence fingerprint: 47a810793bd74b575a245883651e51987a0f9065efdab4a5204b0f84f89ef426

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
