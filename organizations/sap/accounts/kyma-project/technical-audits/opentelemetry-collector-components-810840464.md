# kyma-project/opentelemetry-collector-components

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/opentelemetry-collector-components
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:59:32+00:00

## Project purpose

Contains a custom distribution of the OTel Collector Contrib bundle with additional OTel Collector components used by the Kyma Telemetry module. The additional components are either general and planned to be contributed to the upstream contrib repo, or Kyma-specific.

## Why this project is used

Contains Otel Collector components that are not pushed to upstream (yet) or components that are Kyma specific

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/beorn7/perks, github.com/cenkalti/backoff/v5, github.com/cenkalti/backoff/v7, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/ebitengine/purego, github.com/emicklei/go-restful/v3, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-ole/go-ole, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-viper/mapstructure/v2, github.com/gobwas/glob, github.com/google/gnostic-models, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/go-version, github.com/hashicorp/golang-lru/v2, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/knadh/koanf/maps, github.com/knadh/koanf/providers/confmap, github.com/knadh/koanf/v2, github.com/kyma-project/opentelemetry-collector-components/receiver/dummyreceiver, github.com/lufia/plan9stats, github.com/mitchellh/copystructure, github.com/mitchellh/reflectwalk, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/power-devops/perfstat, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/otlptranslator, github.com/prometheus/procfs, github.com/shirou/gopsutil/v4, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/tklauser/go-sysconf, github.com/tklauser/numcpus, github.com/x448/float16, github.com/yusufpapurcu/wmi, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/collector/client, go.opentelemetry.io/collector/component, go.opentelemetry.io/collector/component/componentstatus, go.opentelemetry.io/collector/component/componenttest, go.opentelemetry.io/collector/config/configopaque, go.opentelemetry.io/collector/config/configoptional, go.opentelemetry.io/collector/config/configretry, go.opentelemetry.io/collector/config/configtelemetry, go.opentelemetry.io/collector/confmap, go.opentelemetry.io/collector/confmap/xconfmap, go.opentelemetry.io/collector/connector, go.opentelemetry.io/collector/connector/connectortest, go.opentelemetry.io/collector/connector/xconnector, go.opentelemetry.io/collector/consumer, go.opentelemetry.io/collector/consumer/consumererror, go.opentelemetry.io/collector/consumer/consumererror/xconsumererror, go.opentelemetry.io/collector/consumer/consumertest, go.opentelemetry.io/collector/consumer/xconsumer, go.opentelemetry.io/collector/exporter, go.opentelemetry.io/collector/exporter/debugexporter, go.opentelemetry.io/collector/exporter/exporterhelper, go.opentelemetry.io/collector/exporter/exporterhelper/xexporterhelper, go.opentelemetry.io/collector/exporter/exportertest, go.opentelemetry.io/collector/exporter/xexporter, go.opentelemetry.io/collector/extension, go.opentelemetry.io/collector/extension/extensioncapabilities, go.opentelemetry.io/collector/extension/extensiontest, go.opentelemetry.io/collector/extension/xextension, go.opentelemetry.io/collector/featuregate, go.opentelemetry.io/collector/internal/componentalias, go.opentelemetry.io/collector/internal/fanoutconsumer, go.opentelemetry.io/collector/internal/telemetry, go.opentelemetry.io/collector/otelcol, go.opentelemetry.io/collector/pdata, go.opentelemetry.io/collector/pdata/pprofile, go.opentelemetry.io/collector/pdata/testdata, go.opentelemetry.io/collector/pdata/xpdata, go.opentelemetry.io/collector/pipeline, go.opentelemetry.io/collector/pipeline/xpipeline, go.opentelemetry.io/collector/processor, go.opentelemetry.io/collector/processor/batchprocessor, go.opentelemetry.io/collector/processor/processortest, go.opentelemetry.io/collector/processor/xprocessor, go.opentelemetry.io/collector/receiver, go.opentelemetry.io/collector/receiver/receivertest, go.opentelemetry.io/collector/receiver/xreceiver, go.opentelemetry.io/collector/service, go.opentelemetry.io/collector/service/hostcapabilities, go.opentelemetry.io/contrib/otelconf, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploggrpc, go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploghttp, go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc, go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp, go.opentelemetry.io/otel/exporters/prometheus, go.opentelemetry.io/otel/exporters/stdout/stdoutlog, go.opentelemetry.io/otel/exporters/stdout/stdoutmetric, go.yaml.in/yaml/v2
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: hack/scripts/check_artifacts_existence.sh, hack/scripts/check_release_tag.sh, hack/scripts/create_branch_and_tag.sh, internal/components/components.go

## Setup and usage

- Installation: TBD: Explain the steps to install your project. If there are multiple installation options, mention the recommended one and include others in a separate document. Create an ordered list for each installation task.
- Usage: TBD: Explain how to use the project. You can create multiple subsections (H3). Include the instructions or provide links to the related documentation.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/opentelemetry-collector-components/blob/main/README.md
- README SHA: 48c784e4ecf4df44614e5bf4940ed07dfe6561f4
- Manifests: go.mod, Makefile, otel-collector/Dockerfile, cmd/otelkymacol/Makefile, internal/k8sconfig/go.mod, internal/k8sconfig/Makefile
- Sampled source files: hack/scripts/check_artifacts_existence.sh, hack/scripts/check_release_tag.sh, hack/scripts/create_branch_and_tag.sh, internal/components/components.go
- Git tree state: captured
- Evidence fingerprint: d9365109798a7fd85ad1802039ac1239fac0b67abddcb0349c675497aada094d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
