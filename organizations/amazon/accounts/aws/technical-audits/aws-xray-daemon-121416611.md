# aws/aws-xray-daemon

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-xray-daemon
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:07:08+00:00

## Project purpose

The AWS X-Ray daemon is a software application that listens for traffic on UDP port 2000, gathers raw segment data, and relays it to the AWS X-Ray API. The daemon works in conjunction with the AWS X-Ray SDKs and must be running so that data sent by the SDKs can reach the X-Ray service. For more information, see AWS X-Ray Daemon.

## Why this project is used

The AWS X-Ray daemon listens for traffic on UDP port 2000, gathers raw segment data, and relays it to the AWS X-Ray API.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, HCL, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/StackExchange/wmi, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/aws-sdk-go-v2/service/xray, github.com/aws/smithy-go, github.com/cihub/seelog, github.com/davecgh/go-spew, github.com/go-ole/go-ole, github.com/pmezard/go-difflib, github.com/shirou/gopsutil, github.com/stretchr/objx, github.com/stretchr/testify, golang.org/x/net, golang.org/x/sys, golang.org/x/text, gopkg.in/yaml.v2
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/tracing/daemon.go, cmd/tracing/tracing.go, cmd/tracing/tracing_windows.go, pkg/bufferpool/bufferpool.go

## Setup and usage

- Daemon Usage (command line args): Usage: xray [options]
- Daemon Usage (command line args): | -a | --resource-arn | Amazon Resource Name (ARN) of the AWS resource running the daemon. |
- Daemon Usage (command line args): | -o | --local-mode | Don't check for EC2 instance metadata. |
- Daemon Usage (command line args): | -m | --buffer-memory | Change the amount of memory in MB that buffers can use (minimum 3). |
- Daemon Usage (command line args): | -n | --region | Send segments to X-Ray service in a specific region. |
- Daemon Usage (command line args): | -b | --bind | Overrides default UDP address (127.0.0.1:2000). |
- Daemon Usage (command line args): | -t | --bind-tcp | Overrides default TCP address (127.0.0.1:2000). |
- Daemon Usage (command line args): | -r | --role-arn | Assume the specified IAM role to upload segments to a different account. |

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-xray-daemon/blob/master/README.md
- README SHA: af3177b7cb3aa449907835ecb7f09751d588d18d
- Manifests: Dockerfile, go.mod, makefile
- Sampled source files: cmd/tracing/daemon.go, cmd/tracing/tracing.go, cmd/tracing/tracing_windows.go, pkg/bufferpool/bufferpool.go
- Git tree state: captured
- Evidence fingerprint: 8f6298ab2b22a18c22693223ce557ad91ad4bf5cf521c8fdf21f64505a162da4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
