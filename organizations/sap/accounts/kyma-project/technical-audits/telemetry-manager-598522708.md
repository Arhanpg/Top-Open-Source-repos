# kyma-project/telemetry-manager

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/telemetry-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:57:54+00:00

## Project purpose

Telemetry Manager is a Kubernetes operator that fulfils the Kyma module interface. It provides APIs for a managed agent/gateway setup for log, trace, and metric ingestion and dispatching into 3rd-party backend systems, in order to reduce the pain of orchestrating such setup on your own. Read more on the Architecture itself or the general usage of the module.

## Why this project is used

Provides K8S APIs for a managed collector setup for log, trace, and metric ingestion and dispatching into 3rd-party backend systems, in order to reduce the pain of orchestrating such setup on your own

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Python, Go Template, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Masterminds/semver/v3, github.com/alecthomas/participle/v2, github.com/antchfx/xmlquery, github.com/antchfx/xpath, github.com/beorn7/perks, github.com/caarlos0/env/v11, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/elastic/go-grok, github.com/elastic/lunes, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/expr-lang/expr, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-viper/mapstructure/v2, github.com/gobwas/glob, github.com/goccy/go-json, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/uuid, github.com/hashicorp/go-version, github.com/hashicorp/golang-lru, github.com/hashicorp/golang-lru/v2, github.com/iancoleman/strcase, github.com/json-iterator/go, github.com/klauspost/cpuid/v2, github.com/knadh/koanf/maps, github.com/knadh/koanf/providers/confmap, github.com/knadh/koanf/v2, github.com/kylelemons/godebug, github.com/lightstep/go-expohisto, github.com/magefile/mage, github.com/mitchellh/copystructure, github.com/mitchellh/reflectwalk, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/gomega, github.com/open-telemetry/opentelemetry-collector-contrib/internal/coreinternal, github.com/open-telemetry/opentelemetry-collector-contrib/internal/filter, github.com/open-telemetry/opentelemetry-collector-contrib/internal/pdatautil, github.com/open-telemetry/opentelemetry-collector-contrib/pkg/expohisto, github.com/open-telemetry/opentelemetry-collector-contrib/pkg/ottl, github.com/open-telemetry/opentelemetry-collector-contrib/pkg/ottl/contexts/xprofile, github.com/open-telemetry/opentelemetry-collector-contrib/pkg/ottl/xottl, github.com/open-telemetry/opentelemetry-collector-contrib/processor/filterprocessor, github.com/open-telemetry/opentelemetry-collector-contrib/processor/transformprocessor, github.com/pandatix/go-abnf, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/pflag, github.com/stretchr/objx, github.com/stretchr/testify, github.com/twmb/murmur3, github.com/ua-parser/uap-go, github.com/x448/float16, github.com/zeebo/xxh3, go.opentelemetry.io/collector/client, go.opentelemetry.io/collector/component, go.opentelemetry.io/collector/confmap, go.opentelemetry.io/collector/consumer, go.opentelemetry.io/collector/consumer/xconsumer, go.opentelemetry.io/collector/featuregate, go.opentelemetry.io/collector/internal/componentalias, go.opentelemetry.io/collector/pdata, go.opentelemetry.io/collector/pdata/pprofile, go.opentelemetry.io/collector/pdata/xpdata, go.opentelemetry.io/collector/pipeline, go.opentelemetry.io/collector/pipeline/xpipeline, go.opentelemetry.io/collector/processor, go.opentelemetry.io/collector/processor/processorhelper, go.opentelemetry.io/collector/processor/processorhelper/xprocessorhelper, go.opentelemetry.io/collector/processor/xprocessor, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, go.uber.org/multierr, go.uber.org/zap
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: dependencies/chown/main.go, dependencies/directory-size-exporter/main.go, dependencies/fault-backend/main.go, dependencies/populateimages/main.go

## Setup and usage

- Installation: See the installation instruction.
- Usage: See the user documentation.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/telemetry-manager/blob/main/README.md
- README SHA: 413d45d2c6aadcc8706906212a42739c1f9ba1a3
- Manifests: Dockerfile, go.mod, Makefile, dependencies/chown/Dockerfile, dependencies/chown/go.mod, dependencies/directory-size-exporter/Dockerfile
- Sampled source files: dependencies/chown/main.go, dependencies/directory-size-exporter/main.go, dependencies/fault-backend/main.go, dependencies/populateimages/main.go
- Git tree state: captured
- Evidence fingerprint: cdf2a5ea12c66dbdb98aaeeb6e302ec2fda03ba52f471bcb8482b35305f9d95d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
