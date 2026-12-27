# aws/go-kafka-event-source

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/go-kafka-event-source
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:04:48+00:00

## Project purpose

**This repository has been archived, and no additional maintenance, development, bug fixes, or security fixes should be expected. No issues or pull requests will be addressed on this repository going forward. This repository remains visible for historical reference, but we do not support or recommend usage of the contents of this repository. If you fork this repository, please be mindful to respect the licensing and copyright attribution of its contents, as archiving the repository does not change the ownership or permissions of the contents.**

## Why this project is used

Go/Kafka client library for developing event sourcing applications

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/kafka, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/cespare/xxhash/v2, github.com/google/btree, github.com/google/uuid, github.com/json-iterator/go, github.com/klauspost/compress, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/pierrec/lz4/v4, github.com/stretchr/testify, github.com/twmb/franz-go, github.com/twmb/franz-go/pkg/kadm, github.com/twmb/franz-go/pkg/kmsg, golang.org/x/crypto
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: msk/cluster.go, msk/cluster_test.go, streams/async_batcher.go, streams/async_batcher_test.go

## Setup and usage

- Getting Started: This repository is organized into several modules. The primary module being "streams".
- Getting Started: To use GKES in your go program, simply add it as you would any other Go module.
- Getting Started: go get github.com/aws/go-kafka-event-source/streams
- Getting Started: If you are using AWS MSK, you may find the provided "msk" module useful for cluster connectivity, though this is not required.
- Getting Started: go get github.com/aws/go-kafka-event-source/msk
- Getting Started: For API documentation on these modules, see https://pkg.go.dev/github.com/aws/go-kafka-event-source/streams and https://pkg.go.dev/github.com/aws/go-kafka-event-source/msk. The docs folder also contains detailed examples.

## Limitations and caveats

- Compatibility Notes: It is recommnded tp use Go v1.19.2 or greater for GKES. There was a known compiler issue in previous versions of Go 1.19 which prevented modules using GKES from compiling. There was a back-port fix made to previous versions of Go, but it probably simpler and safer to update your Go environment to the latest available if you run into this issue.
- Compatibility Notes: GKES has been extensively test with Kafka 3.2 but should be fine to use with any Kafka version > 2.5.1. Kafka versions < 2.5.1 are not likely to be compatible with GKES due to transaction semantics, and they have not been tested.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/go-kafka-event-source/blob/main/README.md
- README SHA: 7ecb70be7ede02ef4dce2a43def650e1fcfd008e
- Manifests: msk/go.mod, streams/go.mod
- Sampled source files: msk/cluster.go, msk/cluster_test.go, streams/async_batcher.go, streams/async_batcher_test.go
- Git tree state: captured
- Evidence fingerprint: ba36bba0361540f9730e0cf39b6e9110e87127284fdbef2109e54a9cd1719af5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
