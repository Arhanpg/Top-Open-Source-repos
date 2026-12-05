# awslabs/amazon-ec2-instance-qualifier

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-ec2-instance-qualifier
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:02:34+00:00

## Project purpose

How do users know which EC2 instance types are compatible with their application? Currently, there exists no tooling or baselining of any kind provided by AWS. If a user wants to see which of the 250+ different instance types are acceptable, then the user must spin up each instance type individually and test their application’s performance. Spot users often find themselves asking this question when they are told to utilize as many different instance types as possible in order to reduce the chance of spot interruptions. Still, most users will only ever choose a small subset of what could be acceptable due to the pain and cost of manual testing.

## Why this project is used

A CLI tool that automates benchmarking on a range of EC2 instance types.

## Core features

- Executes test suite on a range of EC2 instance types in parallel and persists test results and execution times: Executes test suite on a range of EC2 instance types in parallel and persists test results and execution times
  - Evidence: README.md#Major Features
- Installs and configures CloudWatch Agent on each instance type for capturing benchmark data: Installs and configures CloudWatch Agent on each instance type for capturing benchmark data
  - Evidence: README.md#Major Features
- Instance-Qualifier uses the following for benchmarking: cpu_usage_active and mem_used_percent: Instance-Qualifier uses the following for benchmarking: cpu_usage_active and mem_used_percent
  - Evidence: README.md#Major Features
- More information on these metrics can be found here: More information on these metrics can be found here
  - Evidence: README.md#Major Features
- Provides an ingress point for users to add their own logic to be executed in instance user data via --custom-script flag: Provides an ingress point for users to add their own logic to be executed in instance user data via --custom-script flag
  - Evidence: README.md#Major Features
- Supports asynchronous functionality, which means users can exit the CLI after tests begin and resume the session at a later time to fetch the results: Supports asynchronous functionality, which means users can exit the CLI after tests begin and resume the session at a later time to fetch the results
  - Evidence: README.md#Major Features
- Uses AWS CloudFormation to manage all resources: Uses AWS CloudFormation to manage all resources
  - Evidence: README.md#Major Features
- Creates an S3 bucket to store test results, instance logs, user configuration and CloudFormation template: Creates an S3 bucket to store test results, instance logs, user configuration and CloudFormation template
  - Evidence: README.md#Major Features
- Implements mechanisms to ensure infrastructure deletion for various edge cases: Implements mechanisms to ensure infrastructure deletion for various edge cases
  - Evidence: README.md#Major Features

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go, github.com/google/uuid, github.com/mitchellh/go-homedir, github.com/olekukonko/tablewriter, github.com/smartystreets/goconvey, gopkg.in/ini.v1
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/agent/agent.go, cmd/agent/agent_internal_test.go, cmd/cli/ec2-instance-qualifier.go, pkg/agent/agent.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-ec2-instance-qualifier/blob/main/README.md
- README SHA: 4c776547d1388172105eefbeabebec2ac8577a83
- Manifests: go.mod, Makefile, test/app-for-e2e/go.mod, test/go-report-card-test/Dockerfile, test/license-test/Dockerfile, test/readme-test/Dockerfile
- Sampled source files: cmd/agent/agent.go, cmd/agent/agent_internal_test.go, cmd/cli/ec2-instance-qualifier.go, pkg/agent/agent.go
- Git tree state: captured
- Evidence fingerprint: 3642cdbc9008d1122eeed27ea2c8ce5955f82fa51330b37bf2d21ca39911c28c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
