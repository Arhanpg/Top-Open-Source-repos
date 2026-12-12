# aws/aws-codeguru-cli

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-codeguru-cli
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T03:00:11+00:00

## Project purpose

Simple CLI wrapper for CodeGuru reviewer that provides a one-line command to scan a local clone of a repository and receive results. This CLI wraps the AWS CLI commands to communicate with AWS CodeGuru Reviewer. Using CodeGuru Reviewer may generate metering fees in your AWS account. See the CodeGuru Reviewer pricing for details.

## Why this project is used

Command line wrapper to interact with CodeGuru Reviewer

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Perl
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/gurureviewercli/Main.java, src/main/java/com/amazonaws/gurureviewercli/adapter/ArtifactAdapter.java, src/main/java/com/amazonaws/gurureviewercli/adapter/AssociationAdapter.java, src/main/java/com/amazonaws/gurureviewercli/adapter/GitAdapter.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-codeguru-cli/blob/main/README.md
- README SHA: a7a923235bbf58503f0a8c0a97f17eace118b4b4
- Manifests: build.gradle
- Sampled source files: src/main/java/com/amazonaws/gurureviewercli/Main.java, src/main/java/com/amazonaws/gurureviewercli/adapter/ArtifactAdapter.java, src/main/java/com/amazonaws/gurureviewercli/adapter/AssociationAdapter.java, src/main/java/com/amazonaws/gurureviewercli/adapter/GitAdapter.java
- Git tree state: captured
- Evidence fingerprint: 7f3bcd642308cbe7b1c2cc7fd9e4d7ac580cfb04a382170163bddffd43965a00

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
