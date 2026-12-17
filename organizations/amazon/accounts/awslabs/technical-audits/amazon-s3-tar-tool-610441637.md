# awslabs/amazon-s3-tar-tool

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-s3-tar-tool
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:56:09+00:00

## Project purpose

s3tar is utility tool to create a tarball of existing objects in Amazon S3.

## Why this project is used

A utility tool to create a tarball of existing objects in Amazon S3

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/feature/s3/manager, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/cpuguy83/go-md2man/v2, github.com/jmespath/go-jmespath, github.com/remeh/sizedwaitgroup, github.com/russross/blackfriday/v2, github.com/urfave/cli/v2, github.com/xrash/smetrics, golang.org/x/sync
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/bucket-dist/main.go, cmd/s3tar/main.go, cmd/bucket-dist/main_test.go, cmd/s3tar/main_test.go

## Setup and usage

- Usage: The tool follows the tar syntax for creation and extraction of tarballs with a few additions to support Amazon S3 operations.
- Usage: | flag | description | required |
- Usage: |--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------|
- Usage: | -c | create | yes, unless using -x |
- Usage: | -x | extract | yes, unless using -c |
- Usage: | -C | destination to extract | yes when using -x |
- Usage: | -f | file that will be generated or extracted: s3://bucket/prefix/file.tar | yes |
- Usage: | -t | list files in archive | no |

## Limitations and caveats

- Limitations of the tool: This tool still has the same limitations of Multipart Object sizes:
- Limitations of the tool: - The cumulative size of the TAR must be over 5MB
- Limitations of the tool: - The final size cannot be larger than 5TB
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-s3-tar-tool/blob/main/README.md
- README SHA: edae2da515999b6f30383da3299313b9aa2407f7
- Manifests: go.mod, Makefile, cmd/bucket-dist/go.mod
- Sampled source files: cmd/bucket-dist/main.go, cmd/s3tar/main.go, cmd/bucket-dist/main_test.go, cmd/s3tar/main_test.go
- Git tree state: captured
- Evidence fingerprint: f6bd6a8833e998aa4d71e6225a470ab470eeeb190ba73ea548aed3c7f3e309e0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
