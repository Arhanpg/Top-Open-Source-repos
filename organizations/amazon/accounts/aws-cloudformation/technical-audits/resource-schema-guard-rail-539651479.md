# aws-cloudformation/resource-schema-guard-rail

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/resource-schema-guard-rail
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T01:01:08+00:00

## Project purpose

AWS CloudFormation Resource Schema Guard Rail is an open-source tool, which uses CloudFormation Guard policy-as-code evaluation engine to assess resource schema compliance. It validates json resource schemas against the AWS CloudFormation modeling best practices.

## Why this project is used

The CloudFormation Resource Schema Guard Rail allows you to evaluate resource schema compliance against CloudFormation enforced best practices

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Kotlin, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, @types/vscode, StrEnum, c8, cfn_guard_rs, coverage, deepdiff, jsonc-parser, jsonschema, pip, pre-commit, pylint, pytest, pytest-cov, pytest-random-order, rich, typescript, wheel
- Build/package tools: Gradle Kotlin build file, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cli.py, intellij-extension/src/main/kotlin/com/amazon/guardrail/CloudFormationSchemaFetcher.kt, intellij-extension/src/main/kotlin/com/amazon/guardrail/DataModels.kt, intellij-extension/src/main/kotlin/com/amazon/guardrail/GuardRailAnnotator.kt

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/resource-schema-guard-rail/blob/main/README.md
- README SHA: f6ba6c2b1abfd98806294dddc2b27422e4566311
- Manifests: requirements.txt, setup.py, intellij-extension/build.gradle.kts, vscode-extension/package.json
- Sampled source files: src/cli.py, intellij-extension/src/main/kotlin/com/amazon/guardrail/CloudFormationSchemaFetcher.kt, intellij-extension/src/main/kotlin/com/amazon/guardrail/DataModels.kt, intellij-extension/src/main/kotlin/com/amazon/guardrail/GuardRailAnnotator.kt
- Git tree state: captured
- Evidence fingerprint: b1eda2a8a822080fded48277ed6be71430763d33299d7ae5c7e8962ea885b5fb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
