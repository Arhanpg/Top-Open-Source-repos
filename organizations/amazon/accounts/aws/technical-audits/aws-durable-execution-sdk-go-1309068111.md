# aws/aws-durable-execution-sdk-go

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-durable-execution-sdk-go
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:59:18+00:00

## Project purpose

A durable function is a Lambda function whose progress the service checkpoints as it runs. The SDK records the result of each operation when the operation completes. An invocation ends when the handler suspends on a timer, on an external signal, or on the function timeout. The service then invokes the function again. On that invocation the SDK replays the recorded results instead of running the completed work again, and the handler continues from the first operation that has no recorded result. The overall orchestration can run for up to a year, because the durable execution spans multiple Lambda invocations and consumes no compute while it waits.

## Why this project is used

AWS Durable Execution SDK for Go

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-durable-execution-sdk-go, github.com/aws/aws-durable-execution-sdk-go/telemetry, github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/dynamodb/attributevalue, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/cloudwatchlogs, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/dynamodbstreams, github.com/aws/aws-sdk-go-v2/service/eventbridge, github.com/aws/aws-sdk-go-v2/service/firehose, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/endpoint-discovery, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/lambda, github.com/aws/aws-sdk-go-v2/service/rdsdata, github.com/aws/aws-sdk-go-v2/service/redshiftdata, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sqs, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/golangci/plugin-module-register, golang.org/x/mod, golang.org/x/sync, golang.org/x/tools
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: analysis/cmd/durablelint/main.go, .github/scripts/release/main.go, conformance-telemetry/telemetry_1_success/main.go, conformance-telemetry/telemetry_2_failure/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: information about reporting security issues.

## Evidence and provenance

- README: https://github.com/aws/aws-durable-execution-sdk-go/blob/main/README.md
- README SHA: fc17a2654db5eebcd4acb3166b8a67eda50c70ce
- Manifests: go.mod, Makefile, analysis/go.mod, conformance-telemetry/go.mod, conformance/go.mod, examples/go.mod
- Sampled source files: analysis/cmd/durablelint/main.go, .github/scripts/release/main.go, conformance-telemetry/telemetry_1_success/main.go, conformance-telemetry/telemetry_2_failure/main.go
- Git tree state: captured
- Evidence fingerprint: beb8e6ddd1c91d27526c150f56119bc57c66bc1fd8d8b62057c538a1f094ee32

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
