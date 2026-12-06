# cdklabs/cfn-resources

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cfn-resources
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:22:57+00:00

## Project purpose

> Prints the list of resource types and logical IDs from a CloudFormation > template.

## Why this project is used

> Prints the list of resource types and logical IDs from a CloudFormation > template.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, prettier, projen, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/cli.ts, .projenrc.ts

## Setup and usage

- Installation: npm i -g cfn-resources
- Usage: $ cat my-template.json | cfn-resources
- Usage: AWS::AutoScaling::AutoScalingGroup WebServerGroup
- Usage: AWS::AutoScaling::LaunchConfiguration LaunchConfig
- Usage: AWS::AutoScaling::ScalingPolicy WebServerScaleUpPolicy
- Usage: AWS::AutoScaling::ScalingPolicy WebServerScaleDownPolicy
- Usage: AWS::CloudWatch::Alarm CPUAlarmHigh
- Usage: AWS::CloudWatch::Alarm CPUAlarmLow

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/cfn-resources/blob/main/README.md
- README SHA: 1035d0a2a54c68dd7f4da97a1998b3911df2d056
- Manifests: package.json
- Sampled source files: src/index.ts, src/cli.ts, .projenrc.ts
- Git tree state: captured
- Evidence fingerprint: 65844e4dd5ad457e9bad3ef93c032c30837431e80f9904f0650dc74786582770

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
