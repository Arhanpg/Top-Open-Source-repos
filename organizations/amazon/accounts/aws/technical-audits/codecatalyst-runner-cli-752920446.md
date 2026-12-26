# aws/codecatalyst-runner-cli

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/codecatalyst-runner-cli
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:37:16+00:00

## Project purpose

**This repository has been archived, and no additional maintenance, development, bug fixes, or security fixes should be expected. No issues or pull requests will be addressed on this repository going forward. This repository remains visible for historical reference, but we do not support or recommend usage of the contents of this repository. If you fork this repository, please be mindful to respect the licensing and copyright attribution of its contents, as archiving the repository does not change the ownership or permissions of the contents.**

## Why this project is used

CLI to run CodeCatalyst workflows locally 🧰

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws/codecatalyst-adk-core, @aws/codecatalyst-adk-utils, @aws/codecatalyst-project, @aws/codecatalyst-run-summaries, @aws/codecatalyst-space, @tsconfig/node16, @types/node, @vercel/ncc, dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/Microsoft/go-winio, github.com/ProtonMail/go-crypto, github.com/apparentlymart/go-textseg/v15, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/codecatalyst-runner-cli/command-runner, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cenkalti/backoff/v4, github.com/cespare/xxhash/v2, github.com/chzyer/readline, github.com/cloudflare/circl, github.com/containerd/containerd, github.com/containerd/log, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/distribution/reference, github.com/docker/cli, github.com/docker/distribution, github.com/docker/docker, github.com/docker/docker-credential-helpers, github.com/docker/go, github.com/docker/go-connections, github.com/docker/go-metrics, github.com/docker/go-units, github.com/emirpasic/gods, github.com/felixge/httpsnoop, github.com/fvbommel/sortorder, github.com/gdamore/encoding, github.com/gdamore/tcell/v2, github.com/go-git/gcfg, github.com/go-git/go-billy/v5, github.com/go-git/go-git/v5, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/google/uuid, github.com/gorilla/mux, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/inconshreveable/mousetrap, github.com/jbenet/go-context, github.com/kballard/go-shellquote, github.com/kevinburke/ssh_config, github.com/klauspost/compress, github.com/lucasb-eyer/go-colorful, github.com/manifoldco/promptui, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/miekg/pkcs11, github.com/moby/docker-image-spec, github.com/moby/patternmatcher, github.com/moby/sys/sequential, github.com/moby/sys/user, github.com/moby/term, github.com/morikuni/aec, github.com/munnerz/goautoneg, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/opencontainers/selinux, github.com/owenrumney/go-sarif, github.com/pjbgf/sha1cd, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rivo/tview, github.com/rivo/uniseg, github.com/rs/zerolog, github.com/sergi/go-diff, github.com/sirupsen/logrus, github.com/skeema/knownhosts, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/objx, github.com/stretchr/testify, github.com/theupdateframework/notary, github.com/xanzy/ssh-agent, github.com/zclconf/go-cty, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, golang.org/x/crypto, golang.org/x/net, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time
- Build/package tools: Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: codecatalyst-runner/pkg/workflows/testdata/exemplar-codecatalyst-action/lib/index.js, codecatalyst-runner/pkg/workflows/testdata/exemplar-codecatalyst-action/lib/index.ts, command-runner/pkg/runner/testdata/workingdir/basic/main.py, codecatalyst-runner/main.go

## Setup and usage

- Installation: To install with homebrew:
- Installation: brew install aws/tap/codecatalyst-runner-cli
- Installation: To install manually, we're distributing binaries from our GitHub releases:
- Installation: Instructions for installing for your platform
- Installation: | OS | Platform | Command to install |
- Installation: |----|----------|--------------------|
- Installation: | MacOS | x86 (64-bit) | curl -sL https://github.com/aws/codecatalyst-runner-cli/releases/latest/download/ccr_Darwin_x86_64.tar.gz -o - \| tar -zx ccr && sudo mv ccr /usr/local/bin/ccr && ccr --help |
- Installation: | MacOS | ARM | curl -sL https://github.com/aws/codecatalyst-runner-cli/releases/latest/download/ccr_Darwin_arm64.tar.gz -o - \| tar -zx ccr && sudo mv ccr /usr/local/bin/ccr && ccr --help |

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/codecatalyst-runner-cli/blob/main/README.md
- README SHA: 4ce85c5d4d3be3d1002fcdb1a9f79622daf567f0
- Manifests: Makefile, codecatalyst-runner/go.mod, codecatalyst-runner/Makefile, command-runner/go.mod, command-runner/Makefile, codecatalyst-runner/pkg/workflows/testdata/exemplar-codecatalyst-action/package.json
- Sampled source files: codecatalyst-runner/pkg/workflows/testdata/exemplar-codecatalyst-action/lib/index.js, codecatalyst-runner/pkg/workflows/testdata/exemplar-codecatalyst-action/lib/index.ts, command-runner/pkg/runner/testdata/workingdir/basic/main.py, codecatalyst-runner/main.go
- Git tree state: captured
- Evidence fingerprint: cd01932e54edd815aa5c799327d6d3bdd2edbce3385fae5fd7a6b1a1031db0f3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
