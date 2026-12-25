# aws/aws-xray-sdk-go

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-xray-sdk-go
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:12:28+00:00

## Project purpose

[The AWS X-Ray SDKs will enter maintenance mode on **February 25, 2026**][xray-sdk-daemon-timeline]. During maintenance mode, the X-Ray SDKs and Daemon will only receive critical bug fixes and security updates, and will not be updated to support new features.

## Why this project is used

AWS X-Ray SDK for the Go programming language.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/DATA-DOG/go-sqlmock, github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/route53, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/aws-xray-sdk-go/v2, github.com/aws/smithy-go, github.com/davecgh/go-spew, github.com/grpc-ecosystem/go-grpc-middleware/v2, github.com/jmespath/go-jmespath, github.com/klauspost/compress, github.com/molecule-man/go-brrr, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/stretchr/testify, github.com/valyala/bytebufferpool, github.com/valyala/fasthttp, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: awsplugins/beanstalk/beanstalk.go, awsplugins/ec2/ec2.go, awsplugins/ec2/ec2_test.go, awsplugins/ecs/ecs.go

## Setup and usage

- Quick Start: import "github.com/aws/aws-xray-sdk-go/v2/xray"
- Quick Start: xray.Configure(xray.Config{
- Quick Start: DaemonAddr: "127.0.0.1:2000", // default
- Quick Start: ServiceVersion: "1.2.3",
- Quick Start: xray uses an interface for its logger:
- Quick Start: type Logger interface {
- Quick Start: Log(level LogLevel, msg fmt.Stringer)
- Quick Start: LogLevelDebug LogLevel = iota + 1

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-xray-sdk-go/blob/master/README.md
- README SHA: 09483589f204f1fc0fff76a3a6b6d9a4acb3ee32
- Manifests: go.mod, makefile, integration-tests/distributioncheck/go.mod, sample-apps/http-server/Dockerfile, sample-apps/http-server/go.mod
- Sampled source files: awsplugins/beanstalk/beanstalk.go, awsplugins/ec2/ec2.go, awsplugins/ec2/ec2_test.go, awsplugins/ecs/ecs.go
- Git tree state: captured
- Evidence fingerprint: 9ee38b6e90fba99e8dc8985fa32e4fb992a25aa14838a70d4ae5baea093fe370

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
