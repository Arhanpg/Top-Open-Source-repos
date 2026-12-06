# awslabs/amazon-ecs-intellisense-schema

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-ecs-intellisense-schema
- Default branch: mainline
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T01:58:01+00:00

## Project purpose

This package is to provide an intelligent code completion (IntelliSense) experience for users when writing an Amazon ECS task definition in their Visual Studio Code or JetBrains IDEs. It does so by parsing the Amazon ECS model files from the AWS SDK for Go. With these files, the package generates a JSON schema file that provides code completion, documentation lookup, and error checking. Instructions to build and enable IntelliSense are down below.

## Why this project is used

Generates a JSON schema file that provides intellisense (documentation lookup, code completion,  and syntax validation) for ECS task definition parameters.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: beautifulsoup4, lxml
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/__init__.py, src/api_reader.py, src/intellisense.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-ecs-intellisense-schema/blob/mainline/README.md
- README SHA: fa765cccc10ab0e248b6db61eb82347bee5ad9a2
- Manifests: Dockerfile, requirements.txt
- Sampled source files: src/main.py, src/__init__.py, src/api_reader.py, src/intellisense.py
- Git tree state: captured
- Evidence fingerprint: 378ac601c08f1f682ae0d8a7cbbf7d9d113b075a192dc82071bdd1837ba64c2b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
