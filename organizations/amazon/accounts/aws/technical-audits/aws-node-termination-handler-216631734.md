# aws/aws-node-termination-handler

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-node-termination-handler
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:41:39+00:00

## Project purpose

This project ensures that the Kubernetes control plane responds appropriately to events that can cause your EC2 instance to become unavailable, such as EC2 maintenance events, EC2 Spot interruptions, ASG Scale-In, ASG AZ Rebalance, and EC2 Instance Termination via the API or Console. If not handled, your application code may not stop gracefully, take longer to recover full availability, or accidentally schedule work to nodes that are going down.

## Why this project is used

Gracefully handle EC2 instance shutdown within Kubernetes

## Core features

- Helm installation and event configuration support: Helm installation and event configuration support
  - Evidence: README.md#Major Features
- Webhook feature to send shutdown or restart notification messages: Webhook feature to send shutdown or restart notification messages
  - Evidence: README.md#Major Features
- Unit & integration tests: Unit & integration tests
  - Evidence: README.md#Major Features

## Technology stack

- Languages: Go, Shell, Mustache, Makefile, PowerShell, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/go-ansiterm, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/aws/aws-sdk-go, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/exponent-io/jsonpath, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zerologr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/google/btree, github.com/google/gnostic-models, github.com/google/uuid, github.com/huandu/xstrings, github.com/imdario/mergo, github.com/inconshreveable/mousetrap, github.com/jmespath/go-jmespath, github.com/json-iterator/go, github.com/klauspost/compress, github.com/liggitt/tabwriter, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mitchellh/copystructure, github.com/mitchellh/go-wordwrap, github.com/mitchellh/reflectwalk, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/peterbourgon/diskv, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rs/zerolog, github.com/russross/blackfriday/v2, github.com/shopspring/decimal, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/pflag, github.com/x448/float16, github.com/xlab/treeprint, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/runtime, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/prometheus, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, go.uber.org/multierr, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/yaml.v2, k8s.io/api, k8s.io/apimachinery, k8s.io/cli-runtime, k8s.io/client-go, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/kubectl, k8s.io/utils, sigs.k8s.io/json, sigs.k8s.io/kustomize/api
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/node-termination-handler.go, pkg/config/config.go, pkg/config/config_internal_test.go, pkg/config/config_test.go

## Setup and usage

- Installation and Configuration: The aws-node-termination-handler can operate in two different modes: IMDS Processor and Queue Processor. The enableSqsTerminationDraining helm configuration key or the ENABLE_SQS_TERMINATION_DRAINING environment variable are used to enable the Queue Processor mode of operation. If enableSqsTerminationDraining is set to true, then IMDS paths will NO
- Installation and Configuration: IMDS Processor Mode allows for a fine-grained configuration of IMDS paths that are monitored. There are currently 3 paths supported that can be enabled or disabled by using the following helm configuration keys:
- Installation and Configuration: - enableSpotInterruptionDraining
- Installation and Configuration: - enableRebalanceMonitoring
- Installation and Configuration: - enableScheduledEventDraining
- Installation and Configuration: By default, IMDS mode will only Cordon in response to a Rebalance Recommendation event (all other events are Cordoned and Drained). Cordon is the default for a rebalance event because it's not known if an ASG is being utilized and if that ASG is configured to replace the instance on a rebalance event. If you are using an ASG w/ rebalance recommenda
- Installation and Configuration: Rebalance Recommendation is an early indicator to notify the Spot Instances that they can be interrupted soon. Node Termination Handler supports AZ Rebalance Recommendation only in Queue Processor mode using ASG Lifecycle Hooks. For AZ rebalances the instances are just terminated, using Lifecycle Hooks and EventBridge rule for EC2 Instance-terminat
- Installation and Configuration: The enableSqsTerminationDraining must be set to false for these configuration values to be considered.

## Limitations and caveats

- Kubernetes Compatibility: | NTH Release | K8s v1.37 | K8s v1.36 | K8s v1.35 | K8s v1.34 | K8s v1.33 | K8s v1.32 | K8s v1.31 | K8s v1.30 | K8s v1.29 | K8s v1.28 | K8s v1.27 | K8s v1.26 | K8s v1.25 |
- Kubernetes Compatibility: | :-----------------------------------------------------------------------------------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: | :-------: |
- Kubernetes Compatibility: | v1.25.8 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
- Kubernetes Compatibility: | v1.25.7 | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
- Kubernetes Compatibility: | v1.25.6 | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
- Kubernetes Compatibility: | v1.25.5 | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
- Kubernetes Compatibility: | v1.25.4 | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
- Kubernetes Compatibility: | v1.25.3 | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |

## Evidence and provenance

- README: https://github.com/aws/aws-node-termination-handler/blob/main/README.md
- README SHA: 62c8ac75b4cf92e3ec0ac050e1c11e89de7643dc
- Manifests: Dockerfile, go.mod, Makefile, test/webhook-test-proxy/Dockerfile
- Sampled source files: cmd/node-termination-handler.go, pkg/config/config.go, pkg/config/config_internal_test.go, pkg/config/config_test.go
- Git tree state: captured
- Evidence fingerprint: 182f69af2f749a1b06b47a474cf0c392c4165c450d35ff6544422605c97573b7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
