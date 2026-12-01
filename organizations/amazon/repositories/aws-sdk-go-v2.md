# AWS SDK for Go v2 — Go Clients for AWS Services

- **Company association:** Amazon / AWS
- **Upstream:** [aws/aws-sdk-go-v2](https://github.com/aws/aws-sdk-go-v2)
- **Default branch inspected:** `main`
- **Review status:** Manual README review
- **License:** Apache-2.0
- **Evidence:** [README](https://github.com/aws/aws-sdk-go-v2/blob/main/README.md)

## What the repository is about

AWS SDK for Go v2 is the v2-generation software development kit for using AWS service APIs from Go programs. The README describes a Go-modules-based SDK with service-specific clients and shared configuration packages.

## Why developers use it

Go applications use the SDK to load AWS configuration and credentials, select a region, construct typed service clients and call service operations. It provides a consistent programming interface for AWS service requests across applications and automation.

## Core features documented upstream

1. **Service clients:** service modules such as DynamoDB can be added as Go dependencies.
2. **Configuration loading:** the documented example loads configuration from environment variables, shared credentials and shared configuration files.
3. **Regional configuration:** the example configures an AWS region when loading the default configuration.
4. **Typed client APIs:** the example creates a DynamoDB client from the shared configuration and calls `ListTables`.
5. **Version and migration guidance:** the README links release notes, the SDK developer guide and a migration guide from the v1 SDK.
6. **Community support workflow:** issues and discussions are used for bug reports, feature requests and usage questions.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Primary language | Go |
| Minimum Go version in README | Go 1.24 |
| Dependency management | Go modules (`go mod init`, `go get`) |
| Core packages in the documented example | `github.com/aws/aws-sdk-go-v2/aws`, `config`, `service/dynamodb` |
| Cloud API | AWS service APIs |
| Authentication/configuration | Environment variables, shared credentials and shared configuration files, as described by README |

## Lifecycle and compatibility considerations

The README refers users to the AWS SDKs and Tools maintenance policy and Go version support policy. It states AWS can drop support for Go versions earlier when required to address critical security issues. The selected Go version therefore needs to remain inside the SDK's published support window.

## Practical fit

The SDK is useful for Go services, command-line applications, deployment automation and server-side tools that need to call AWS APIs. It is a client library, not a replacement for AWS service provisioning, IAM policy design or application-level retry/idempotency logic.

## Review boundary

This brief is based on the upstream README and documented example. No Go build, unit tests or AWS API calls were executed; no service-specific packages beyond the README example were reviewed.

## Upstream references

- [Repository](https://github.com/aws/aws-sdk-go-v2)
- [README](https://github.com/aws/aws-sdk-go-v2/blob/main/README.md)
- [AWS SDK for Go v2 Developer Guide](https://docs.aws.amazon.com/sdk-for-go/v2/developer-guide/welcome.html)
- [Migration Guide](https://aws.github.io/aws-sdk-go-v2/docs/migrating/)
