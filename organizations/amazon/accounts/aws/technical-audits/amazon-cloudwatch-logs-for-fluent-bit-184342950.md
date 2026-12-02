# aws/amazon-cloudwatch-logs-for-fluent-bit

- Company: Amazon Web Services
- GitHub account: [aws](https://github.com/aws)
- Repository: https://github.com/aws/amazon-cloudwatch-logs-for-fluent-bit
- Default branch inspected: mainline
- Repository ID: 184342950
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary package/build metadata and selected implementation files inspected; no build, AWS API operation, deployment, test, agent invocation or log-delivery test executed.
- Confidence: high for documented capabilities and selected source behaviour; medium for environment compatibility.

## Project purpose

This repository provides the legacy Go-based CloudWatch Logs output plugin for Fluent Bit. It receives Fluent Bit records, formats and batches them into CloudWatch Logs events, and writes them to configured log groups and streams using the AWS SDK.

## Why this project is used

Operators used the plugin to ship container and host logs collected by Fluent Bit to Amazon CloudWatch Logs, including automatic log group/stream creation, stream naming templates, role assumption and retry/batching controls.

## Core features

- **Fluent Bit output-plugin integration:** Implements the Fluent Bit Go output interface and registers the CloudWatch Logs output with plugin configuration options.
- **Log group and stream management:** Can target configured log groups/streams and create them automatically when configured; stream naming and log group/stream templates can be derived from record fields.
- **Batch construction and size limits:** The implementation batches up to 10,000 events or 1 MiB per PutLogEvents request, rejects/truncates oversized individual events and groups timestamps within the service request window.
- **CloudWatch Logs delivery:** Uses AWS SDK for Go v1 CloudWatch Logs client operations to put events into the selected log stream, with region, endpoint and credential configuration.
- **Credential and role support:** The source imports AWS endpoint, STS assume-role and endpoint-credential providers, supporting AWS credential-chain and role-based deployment patterns.
- **Record formatting and metadata:** Configuration supports selecting a log key, parsing record metadata, adding log format headers and formatting event timestamps.
- **Retry and stream housekeeping:** The plugin includes request handling and log-stream housekeeping logic for service limits, retries and inactive stream cleanup.
- **Fluent Bit deployment integrations:** The README documents container-image usage and Kubernetes/Fluent Bit deployment examples for sending logs from workloads.

## Technology stack

- Languages: Go, C, Shell, Dockerfile, YAML
- Frameworks/libraries: Fluent Bit Go output-plugin API; AWS SDK for Go v1; Amazon CloudWatch Logs API
- Dependencies: github.com/aws/aws-sdk-go v1.55.8, github.com/fluent/fluent-bit-go, github.com/aws/amazon-kinesis-firehose-for-fluent-bit, json-iterator, ksuid, logrus, bytebufferpool, fasttemplate
- Build/package tools: Go modules; Go 1.24.11 module directive; Make; Docker image build/release tooling; Fluent Bit plugin build integration
- Runtimes: Fluent Bit host/runtime with a compatible Go output-plugin build; Go 1.24.11 for current source build
- Databases/storage: Not established / not applicable
- Infrastructure: Amazon CloudWatch Logs; AWS IAM/STS credential chain; Fluent Bit collector/forwarder; Kubernetes/container logging environments
- Platforms: Linux/containerized Fluent Bit deployments; AWS regions configured per output

## Setup and usage

- Deploy Fluent Bit with the CloudWatch output plugin built into the container/image or compiled as the relevant Go plugin, then configure region, log group, log stream naming and AWS credentials.
- Grant the runtime identity appropriate CloudWatch Logs permissions for stream/group description, creation and PutLogEvents operations; use instance/task/pod role mechanisms rather than embedding static keys where possible.
- Configure record key, log group/stream templates, retention/auto-create behaviour and retry options according to the plugin README and deployment examples.
- The implementation enforces CloudWatch PutLogEvents request constraints, including up to 10,000 events and 1 MiB per batch and a maximum 256 KiB per event.
- The README recommends the newer high-performance CloudWatch Logs output implementation available in Fluent Bit; treat this repository as a legacy plugin and evaluate migration before new deployments.
- README, go.mod, cloudwatch/cloudwatch.go and cloudwatch/handlers.go were inspected; no plugin build, Fluent Bit process, AWS credential use or CloudWatch log delivery was run.

## Limitations and caveats

- The repository README points users toward the newer high-performance CloudWatch Logs output plugin in Fluent Bit; this older Go plugin should be considered legacy rather than the default recommendation for a new deployment.
- CloudWatch Logs imposes strict batch and per-event constraints; truncation and batching behaviour can affect oversized payloads and event grouping.
- Actual delivery depends on AWS IAM permissions, region, endpoint availability, credential provider configuration and CloudWatch Logs quotas.
- The source imports AWS SDK for Go v1 and Fluent Bit Go plugin APIs; validate compatibility with the exact Fluent Bit release and build packaging in use.
- No build, log delivery, retry/failure injection, Kubernetes deployment or throughput benchmark was performed.

## Evidence and provenance

- Upstream README: https://github.com/aws/amazon-cloudwatch-logs-for-fluent-bit/blob/mainline/README.md
- README blob SHA recorded in catalogue evidence: `d0ce29e454fd13eb7bba6d0453bfa3e2a2e84693`
- Package/build metadata inspected: go.mod, cloudwatch/cloudwatch.go, cloudwatch/handlers.go
- Selected source files inspected: README.md, go.mod, cloudwatch/cloudwatch.go, cloudwatch/handlers.go
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, deployment, security or performance audit.
