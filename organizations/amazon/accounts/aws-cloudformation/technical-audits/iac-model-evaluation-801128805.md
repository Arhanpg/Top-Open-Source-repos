# aws-cloudformation/iac-model-evaluation

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/iac-model-evaluation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:45:16+00:00

## Project purpose

This repository contains high quality samples of IaC code that can be used to validate trained models. It is meant to be excluded from training data.

## Why this project is used

This repository contains high quality samples of IaC code that can be used to validate trained models. It is meant to be excluded from training data.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, TypeScript, JavaScript, Go, Java, Batchfile, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk-lib, black, cfn-lint, checkov, constructs, github.com/Masterminds/semver/v3, github.com/aws/aws-cdk-go/awscdk/v2, github.com/aws/aws-lambda-go, github.com/aws/constructs-go/constructs/v10, github.com/aws/jsii-runtime-go, github.com/cdklabs/awscdk-asset-awscli-go/awscliv1/v2, github.com/cdklabs/awscdk-asset-kubectl-go/kubectlv20/v2, github.com/cdklabs/awscdk-asset-node-proxy-agent-go/nodeproxyagentv6/v2, github.com/fatih/color, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/yuin/goldmark, golang.org/x/lint, golang.org/x/mod, golang.org/x/sys, golang.org/x/tools, pylint
- Build/package tools: Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdk/go/api_gateway/lambda/main.go, cdk/go/lambda/lambda/main.go, cdk/python/alb/app.py, cdk/python/api-gateway/app.py

## Setup and usage

- **Contributing - Getting Started** 🚀: Get familiar with the repo. The goal is to have examples for CDK, CFN, and TF
- **Contributing - Getting Started** 🚀: for all languages where applicable (e.g. JSON/YAML for CFN, all languages for
- **Contributing - Getting Started** 🚀: CDK) so if a resource is already created but is in written in a different
- **Contributing - Getting Started** 🚀: language, feel free to add support for a different one. Similar applies for
- **Contributing - Getting Started** 🚀: Terraform. We need examples for both the aws and awscc providers.
- **Contributing - Getting Started** 🚀: *Important:* Make sure every code block has a comment above it! These comments
- **Contributing - Getting Started** 🚀: need to be what you would expect a developer to type in as a prompt to
- **Contributing - Getting Started** 🚀: Amazon Q inline code completions.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/iac-model-evaluation/blob/main/README.md
- README SHA: de7d68283ec8e3c9d0714116463e16523159c837
- Manifests: requirements.txt, cdk/python/requirements.txt, cdk/go/api_gateway/go.mod, cdk/go/bucket/go.mod, cdk/go/cloudfront/go.mod, cdk/go/dynamodb_table/go.mod
- Sampled source files: cdk/go/api_gateway/lambda/main.go, cdk/go/lambda/lambda/main.go, cdk/python/alb/app.py, cdk/python/api-gateway/app.py
- Git tree state: captured
- Evidence fingerprint: e7460443cdf4a4f05a1177e1923181a012561326d35b3c3a9b0b33673e297021

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
