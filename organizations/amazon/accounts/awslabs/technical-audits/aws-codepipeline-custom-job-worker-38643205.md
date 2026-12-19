# awslabs/aws-codepipeline-custom-job-worker

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-codepipeline-custom-job-worker
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:32:01+00:00

## Project purpose

Read more about CodePipeline: http://aws.amazon.com/codepipeline/

## Why this project is used

Use this sample to help you develop your own job worker when creating a custom action for AWS CodePipeline. For more information, see Create a Custom Action for a Pipeline. http://docs.aws.amazon.com/codepipeline/latest/userguide/how-to-create-custom-action.html

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk-codepipeline, commons-daemon, jobworker, junit, log4j-api, log4j-core, maven-compiler-plugin, maven-release-plugin, mockito-core
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/codepipeline/jobworker/CodePipelineJobPoller.java, src/main/java/com/amazonaws/codepipeline/jobworker/CodePipelineJobProcessor.java, src/main/java/com/amazonaws/codepipeline/jobworker/configuration/CustomActionJobWorkerConfiguration.java, src/main/java/com/amazonaws/codepipeline/jobworker/configuration/DefaultJobWorkerConfiguration.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-codepipeline-custom-job-worker/blob/master/README.md
- README SHA: 4f16e6b53239bb2ccba0b860fce58b365a14a136
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/codepipeline/jobworker/CodePipelineJobPoller.java, src/main/java/com/amazonaws/codepipeline/jobworker/CodePipelineJobProcessor.java, src/main/java/com/amazonaws/codepipeline/jobworker/configuration/CustomActionJobWorkerConfiguration.java, src/main/java/com/amazonaws/codepipeline/jobworker/configuration/DefaultJobWorkerConfiguration.java
- Git tree state: captured
- Evidence fingerprint: b824e5accb5a3c729334144d0a3e1ea20944d72553da6d814433392fbab03f94

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
