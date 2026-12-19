# Tencent/nf-tencentcloud

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/nf-tencentcloud
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:35:44+00:00

## Project purpose

English | 简体中文

## Why this project is used

nf-tencentcloud is a nextflow plugin designed to add Tencent Cloud Object storage and Tencent Healthcare Omics Platform executor adaptation support to the nextflow workflow engine.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Groovy, Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/groovy/tencent/plugin/nio/CosClient.java, src/main/groovy/tencent/plugin/nio/CosFileAttributes.java, src/main/groovy/tencent/plugin/nio/CosFileAttributesView.java, src/main/groovy/tencent/plugin/nio/CosFileSystem.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Tencent Healthcare Omics Platform: Obtain the TES endpoint and any required bearer token from your platform administrator. An ordinary COS account alone does not provide access to the platform executor. See Tencent Healthcare Omics Platform for platform information.
- Tencent Healthcare Omics Platform: Add the following to the COS configuration when using the platform:
- Tencent Healthcare Omics Platform: endpoint = System.getenv('OMICS_TES_ENDPOINT')
- Tencent Healthcare Omics Platform: accessToken = System.getenv('OMICS_TES_ACCESS_TOKEN')
- Tencent Healthcare Omics Platform: process.executor = 'tencentcloud-omics'
- Tencent Healthcare Omics Platform: Use the endpoint provided for your environment; the executor appends /v1 when needed. tencentcloud.omics.accessToken authenticates TES requests and is separate from the COS sessionToken.

## Evidence and provenance

- README: https://github.com/Tencent/nf-tencentcloud/blob/master/README.md
- README SHA: 4f076c4e950171f7e0fefbc9ad6728b44b116a76
- Manifests: build.gradle, Makefile
- Sampled source files: src/main/groovy/tencent/plugin/nio/CosClient.java, src/main/groovy/tencent/plugin/nio/CosFileAttributes.java, src/main/groovy/tencent/plugin/nio/CosFileAttributesView.java, src/main/groovy/tencent/plugin/nio/CosFileSystem.java
- Git tree state: captured
- Evidence fingerprint: 5be88df215bb07f3d5114f188f9460d8688df9bcc9fcb3110c54f0ec9d22a558

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
