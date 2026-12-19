# GoogleCloudPlatform/cloud-build-local

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-build-local
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:29:42+00:00

## Project purpose

The code remains available for historic purposes.

## Why this project is used

Local Builder runs Google Cloud Build builds locally, allowing faster debugging, less vendor lock-in, and integration into local build and test workflows.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, github.com/client9/misspell, github.com/golang/glog, github.com/golang/lint, github.com/golang/mock, github.com/golang/protobuf, github.com/kisielk/gotool, golang.org/x/lint, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/tools, google.golang.org/appengine, google.golang.org/genproto, honnef.co/go/tools
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: common/common.go, common/common_test.go, config/config.go, config/config_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: * Only one build can be run at a time on a given host.
- Limitations: * The tool works on the following platforms:

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-build-local/blob/master/README.md
- README SHA: 9c51bd5c9e166bb000bcf845604936ddca8c2c6b
- Manifests: integration_tests/Dockerfile, vendor/google.golang.org/grpc/go.mod, vendor/google.golang.org/grpc/Makefile, vendor/gopkg.in/yaml.v2/go.mod, vendor/cloud.google.com/go/firestore/Makefile, vendor/cloud.google.com/go/rpcreplay/Makefile
- Sampled source files: common/common.go, common/common_test.go, config/config.go, config/config_test.go
- Git tree state: captured
- Evidence fingerprint: 7ae62592d7bfde30aaf0067169e10d0cf1e4b326e4327e10454ed50af3f51cb1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
