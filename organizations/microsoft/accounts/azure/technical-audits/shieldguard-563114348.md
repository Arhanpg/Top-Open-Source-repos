# Azure/ShieldGuard

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/ShieldGuard
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:28:56+00:00

## Project purpose

ShieldGuard is a **modular tool** and a **process** for enforcing various kind of validations on structured data. These data can be the JSON/YAML/TOML/XML/... configurations from project source code, or the runtime data from your production environments.

## Why this project is used

Enables best security practices for your project from day zero.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: cuelang.org/go, github.com/BurntSushi/toml, github.com/CycloneDX/cyclonedx-go, github.com/KeisukeYamashita/go-vcl, github.com/OneOfOne/xxhash, github.com/agext/levenshtein, github.com/agnivade/levenshtein, github.com/anchore/go-struct-converter, github.com/apparentlymart/go-textseg/v13, github.com/b4fun/ci, github.com/basgys/goxml2json, github.com/beorn7/perks, github.com/bufbuild/protocompile, github.com/cespare/xxhash/v2, github.com/cockroachdb/apd/v3, github.com/containerd/typeurl/v2, github.com/davecgh/go-spew, github.com/docker/go-units, github.com/fsnotify/fsnotify, github.com/go-akka/configuration, github.com/go-ini/ini, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/gobwas/glob, github.com/gogo/protobuf, github.com/google/go-jsonnet, github.com/google/uuid, github.com/gorilla/mux, github.com/hashicorp/hcl, github.com/hashicorp/hcl/v2, github.com/inconshreveable/mousetrap, github.com/magiconair/properties, github.com/mitchellh/go-wordwrap, github.com/mitchellh/mapstructure, github.com/moby/buildkit, github.com/moby/docker-image-spec, github.com/munnerz/goautoneg, github.com/open-policy-agent/conftest, github.com/open-policy-agent/opa, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pelletier/go-toml/v2, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rcrowley/go-metrics, github.com/sagikazarmark/locafero, github.com/sagikazarmark/slog-shim, github.com/shteou/go-ignore, github.com/sirupsen/logrus, github.com/sourcegraph/conc, github.com/spdx/tools-golang, github.com/spf13/afero, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/pflag, github.com/spf13/viper, github.com/stretchr/testify, github.com/subosito/gotenv, github.com/tchap/go-patricia/v2, github.com/tmccombs/hcl2json, github.com/tonistiigi/go-csvvalue, github.com/xeipuuv/gojsonpointer, github.com/xeipuuv/gojsonreference, github.com/yashtewari/glob-intersection, github.com/zclconf/go-cty, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.uber.org/atomic, go.uber.org/multierr, golang.org/x/exp, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, google.golang.org/protobuf, gopkg.in/ini.v1, gopkg.in/yaml.v2, gopkg.in/yaml.v3, muzzammil.xyz/jsonc, olympos.io/encoding/edn, sigs.k8s.io/yaml
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: sg/cmd/sg/main.go, sg/hack/golangci-lint.sh, sg/internal/armtemplateparser/armtemplateparser.go, sg/internal/armtemplateparser/armtemplateparser_test.go

## Setup and usage

- Quick Start: Get ShieldGuard running in 5 minutes: ./docs/manual/get-started.md

## Limitations and caveats

- Security: Please follow SECURITY.md to report security issues.

## Evidence and provenance

- README: https://github.com/Azure/ShieldGuard/blob/main/README.md
- README SHA: 3cca3b93f2d5119d3274a1b1427e4b5c41149b81
- Manifests: sg/go.mod, sg/Makefile
- Sampled source files: sg/cmd/sg/main.go, sg/hack/golangci-lint.sh, sg/internal/armtemplateparser/armtemplateparser.go, sg/internal/armtemplateparser/armtemplateparser_test.go
- Git tree state: captured
- Evidence fingerprint: 479efd1431e5ccff299e0a03527ff2fcc82392141dd5fccf355b41b169607774

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
