# awslabs/aws-cloudformation-template-builder

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-cloudformation-template-builder
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T19:06:56+00:00

## Project purpose

**NOTICE:** AWS CloudFormation Template Builder is now *deprecated*.

## Why this project is used

aws-cloudformation-template-builder contains cfn-skeleton is a command line tool and Go library that consumes the published CloudFormation specification and generates skeleton CloudFormation templates with mandatory and optional parameters of chosen resource types prefilled with placeholder values.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws-cloudformation/rain, github.com/spf13/pflag
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/cfn-skeleton/main.go, cmd/cfn-skeleton/util.go, build.sh

## Setup and usage

- Installation: You can install cfn-skeleton in one of the following three ways:
- Installation: * Use the snap package
- Installation: * Download the latest release for your operating system.
- Installation: * If you have go installed, run the following:
- Installation: GO111MODULE=on go get github.com/awslabs/aws-cloudformation-template-builder/cmd/cfn-skeleton
- Usage: cfn-skeleton [OPTIONS] [RESOURCE TYPES...]
- Usage: cfn-skeleton is a tool that generates skeleton CloudFormation templates
- Usage: containing definitions for the resource types that you specify.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-cloudformation-template-builder/blob/master/README.md
- README SHA: 473e0b8db77cf1be39e92294433574a67b07e13c
- Manifests: go.mod
- Sampled source files: cmd/cfn-skeleton/main.go, cmd/cfn-skeleton/util.go, build.sh
- Git tree state: captured
- Evidence fingerprint: 2780fe3e8fc18db7c689c54e94e3fb9d30c9acac6b7a80075f7a4a01eae810fd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
