# aws-cloudformation/cloudformation-validate

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/cloudformation-validate
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T08:05:45+00:00

## Project purpose

Fast, offline, embeddable validation for AWS CloudFormation templates.

## Why this project is used

AWS CloudFormation Validate

## Core features

- **Offline-first.** Rules and AWS resource schemas are baked into the binary. Nothing is fetched at runtime.: **Offline-first.** Rules and AWS resource schemas are baked into the binary. Nothing is fetched at runtime.
  - Evidence: README.md#Features
- **Structured diagnostics.** Every finding carries a stable rule ID, severity, precise source span (line/column),: **Structured diagnostics.** Every finding carries a stable rule ID, severity, precise source span (line/column),
  - Evidence: README.md#Features
- **Standalone engines.** The Rego and: **Standalone engines.** The Rego and
  - Evidence: README.md#Features
- **Composite engine (default).** CEL evaluates every built-in rule plus your custom CEL and Guard rules, while a: **Composite engine (default).** CEL evaluates every built-in rule plus your custom CEL and Guard rules, while a
  - Evidence: README.md#Features
- **Additional schemas.** Merge your own CloudFormation resource provider schemas on top of the bundled ones, so: **Additional schemas.** Merge your own CloudFormation resource provider schemas on top of the bundled ones, so
  - Evidence: README.md#Features
- **Custom rules.** Extend validation with your own rules in CEL (JSON), Rego, or: **Custom rules.** Extend validation with your own rules in CEL (JSON), Rego, or
  - Evidence: README.md#Features
- **AWS CLI command validation.** Model a create or update API call as CloudFormation resource state and validate it: **AWS CLI command validation.** Model a create or update API call as CloudFormation resource state and validate it
  - Evidence: README.md#Features
- **Embeddable everywhere.** Use it from the CLI, Rust, Node.js, Python, Go, or the JVM.: **Embeddable everywhere.** Use it from the CLI, Rust, Node.js, Python, Go, or the JVM.
  - Evidence: README.md#Features
- **Built into the AWS CDK.** aws-cdk-lib validates every synthesized template with this library by default through: **Built into the AWS CDK.** aws-cdk-lib validates every synthesized template with this library by default through
  - Evidence: README.md#Features
- **Sub-second** validation for typical templates.: **Sub-second** validation for typical templates.
  - Evidence: README.md#Features

## Technology stack

- Languages: Rust, Python, Open Policy Agent, Go, TypeScript, Kotlin, Shell, C, Java
- Frameworks/libraries: Unknown / not established
- Dependency names: cel-engine, composite-engine, data-source, diagnostics, rego-engine, rules, schema-validator, serde, serde_json, template-model, thiserror, uniffi, validation-engine
- Build/package tools: Gradle Kotlin build file, Cargo manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/bindings-go/bench/main.go, src/bindings-go/src/lib.rs, src/bindings-jvm/src/lib.rs, src/bindings-python/bench/__main__.py

## Setup and usage

- Installation: Use the prebuilt CLI, embed the Rust library, or install a published language binding; this source repository is not
- Installation: | Interface | Published artifact | Install |
- Installation: |-----------|--------------------|---------|
- Installation: | CLI binary | GitHub Releases | Download the newest binary for Linux, macOS, or Windows |
- Installation: | Rust library | crates.io: cloudformation-validate | cargo add cloudformation-validate |
- Installation: | Node.js | npm: @aws/cloudformation-validate | npm install @aws/cloudformation-validate |
- Installation: | Python | PyPI / TestPyPI beta | python3 -m pip install cloudformation-validate |
- Installation: | Go | Go module | go get github.com/aws-cloudformation/cloudformation-validate/src/bindings-go/go@latest |

## Limitations and caveats

- Security: If you discover a potential security issue, please do **not** open a public GitHub issue. Report it privately through
- Security: AWS Vulnerability Reporting instead.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/cloudformation-validate/blob/main/README.md
- README SHA: 2911d470dd2db7dd18aff3b6c0155ba7c838515b
- Manifests: src/Cargo.toml, src/bindings-go/Cargo.toml, src/bindings-jvm/build.gradle.kts, src/bindings-jvm/Cargo.toml, src/bindings-python/Cargo.toml, src/bindings-python/pyproject.toml
- Sampled source files: src/bindings-go/bench/main.go, src/bindings-go/src/lib.rs, src/bindings-jvm/src/lib.rs, src/bindings-python/bench/__main__.py
- Git tree state: captured
- Evidence fingerprint: 5518e2d44633627c3c7fa3bc8c9c4c58777826d8b3b1bc914416ec2005678153

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
