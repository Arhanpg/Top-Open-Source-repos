# awslabs/aws-codepipeline-plugin-for-jenkins

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-codepipeline-plugin-for-jenkins
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:37:29+00:00

## Project purpose

The AWS CodePipeline plugin for Jenkins provides a pre-build SCM and a post-build (publisher) step for your Jenkins project. It will poll for AWS CodePipeline jobs, and download input artifacts. When a build succeeds, it will compress the build artifacts and upload them to AWS CodePipeline.

## Why this project is used

Use this plugin to integrate your Jenkins project with a pipeline in AWS CodePipeline. For more information and step-by-step directions on how to install and configure this plugin, follow the Four Stage Pipeline Tutorial. http://docs.aws.amazon.com/codepipeline/latest/userguide/getting-started-4.html

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-codepipeline, aws-java-sdk-codepipeline, aws-java-sdk-s3, joda-time, mockito-core, plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/codepipeline/jenkinsplugin/ArchiveEntryFactory.java, src/main/java/com/amazonaws/codepipeline/jenkinsplugin/AWSClientFactory.java, src/main/java/com/amazonaws/codepipeline/jenkinsplugin/AWSClients.java, src/main/java/com/amazonaws/codepipeline/jenkinsplugin/AWSCodePipelineJobCredentialsProvider.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-codepipeline-plugin-for-jenkins/blob/master/README.md
- README SHA: 73257f28f36d0997335fd7fcccb215aa89cdbe74
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/codepipeline/jenkinsplugin/ArchiveEntryFactory.java, src/main/java/com/amazonaws/codepipeline/jenkinsplugin/AWSClientFactory.java, src/main/java/com/amazonaws/codepipeline/jenkinsplugin/AWSClients.java, src/main/java/com/amazonaws/codepipeline/jenkinsplugin/AWSCodePipelineJobCredentialsProvider.java
- Git tree state: captured
- Evidence fingerprint: 9e8251c4dd49ce55ea9df7a140ca48306a5fb92bbed91592b728954e906b100f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
