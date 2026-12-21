# rapidsai/gh-nv-gha-aws

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/gh-nv-gha-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T03:44:52+00:00

## Project purpose

gh-nv-gha-aws is a gh extension that allows users to obtain temporary AWS credentials for preconfigured IAM roles based on GitHub organization or team membership.

## Why this project is used

GitHub CLI extension for fetching temporary AWS credentials based on GitHub identity

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/aymanbagabas/go-osc52/v2, github.com/cli/go-gh/v2, github.com/cli/safeexec, github.com/cli/shurcooL-graphql, github.com/go-viper/mapstructure/v2, github.com/gookit/goutil, github.com/gookit/ini/v2, github.com/henvic/httpretty, github.com/inconshreveable/mousetrap, github.com/kr/pretty, github.com/lucasb-eyer/go-colorful, github.com/mattn/go-isatty, github.com/muesli/termenv, github.com/rivo/uniseg, github.com/spf13/cobra, github.com/spf13/pflag, github.com/thlib/go-timezone-local, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, cmd/org.go, cmd/root.go, cmd/team.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/gh-nv-gha-aws/blob/main/README.md
- README SHA: d9aa3ce2e552f496d9233e083f32e3e79b26c064
- Manifests: go.mod
- Sampled source files: main.go, cmd/org.go, cmd/root.go, cmd/team.go
- Git tree state: captured
- Evidence fingerprint: 3ca82a37c01041b9cf160dd7b1484c01ab056633d1e2c3c15a9881ed2f7b958c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
