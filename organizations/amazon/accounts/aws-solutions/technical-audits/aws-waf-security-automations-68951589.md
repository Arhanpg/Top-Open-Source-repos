# aws-solutions/aws-waf-security-automations

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/aws-waf-security-automations
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-20T12:29:39+00:00

## Project purpose

**Important: Security Automations for AWS WAF has been archived. We encourage customers to explore using native AWS WAF capabilities including AWS Managed Rules, native rate-based rules, and the AWS WAF Console for intuitive configuration and management. These native capabilities provide superior functionality, better performance, real-time updates, and enhanced security features compared to the solution.**

## Why this project is used

This solution automatically deploys a single web access control list (web ACL) with a set of AWS WAF rules designed to filter common web-based attacks.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @eslint/js, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, aws-lambda-powertools, aws-xray-sdk, backoff, constructs, cryptography, eslint, globals, jest, jest-sonar-reporter, jinja2, prettier, pyparsing, ts-jest, ts-node, typescript, urllib3
- Build/package tools: npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/infrastructure/lib/aws-waf-security-automations-stack.ts, source/infrastructure/lib/components/athenaPartition/athena-partitions-role.ts, source/infrastructure/lib/components/athenaPartition/athena-partitions.ts, source/infrastructure/lib/components/badBot/bad-bot.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/aws-waf-security-automations/blob/main/README.md
- README SHA: e398c199f34fc6b8d6343fda85a5e8f576a9333a
- Manifests: source/custom_resource/pyproject.toml, source/helper/pyproject.toml, source/infrastructure/package.json, source/ip_retention_handler/pyproject.toml, source/log_parser/pyproject.toml, source/metrics/pyproject.toml
- Sampled source files: source/infrastructure/lib/aws-waf-security-automations-stack.ts, source/infrastructure/lib/components/athenaPartition/athena-partitions-role.ts, source/infrastructure/lib/components/athenaPartition/athena-partitions.ts, source/infrastructure/lib/components/badBot/bad-bot.ts
- Git tree state: captured
- Evidence fingerprint: 3b594ba67b67f73eb2522093a62f4da047e9252898cd95bfcef63efc33060554

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
