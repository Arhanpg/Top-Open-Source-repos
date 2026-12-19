# awslabs/aws-cloudformation-template-formatter

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-cloudformation-template-formatter
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:15:17+00:00

## Project purpose

**NOTICE:** AWS CloudFormation Template Formatter is now *deprecated*.

## Why this project is used

cfn-format is a command line tool and Go library that pretty-prints CloudFormation, adhering to the standards used in AWS documentation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/andrew-d/go-termutil, github.com/aws-cloudformation/rain, github.com/spf13/pflag
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/cfn-format/main.go, build.sh, test.sh, test_part.sh

## Setup and usage

- Installation: You can install cfn-format in one of the following three ways:
- Installation: * Use the snap package
- Installation: * Download the latest release for your operating system.
- Installation: * If you have Go (v1.12 or higher) installed, run the following:
- Installation: GO111MODULE=on go get github.com/awslabs/aws-cloudformation-template-formatter/cmd/cfn-format
- Usage: If you're using vim, you can add the following to your .vimrc to automate running cfn-format when you save a .template file:
- Usage: autocmd BufWritePost *.template silent !cfn-format -w % 2>/dev/null

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-cloudformation-template-formatter/blob/master/README.md
- README SHA: ea82d7b8c7edc9231d7033afe3ce19963952e93e
- Manifests: Dockerfile, go.mod
- Sampled source files: cmd/cfn-format/main.go, build.sh, test.sh, test_part.sh
- Git tree state: captured
- Evidence fingerprint: 1970277a4c309de3f5eb6cbc340a60ed075beaf98650e6e61ce6b360fbad0109

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
