# siemens/production-stack

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/production-stack
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:42:54+00:00

## Project purpose

We host **bi-weekly** community meetings at the following timeslot:

## Why this project is used

Scale from single vLLM instance to distributed vLLM deployment without changing any application code.

## Core features

- **Available vLLM Instances**: Displays the number of healthy instances.: **Available vLLM Instances**: Displays the number of healthy instances.
  - Evidence: README.md#Features
- **Request Latency Distribution**: Visualizes end-to-end request latency.: **Request Latency Distribution**: Visualizes end-to-end request latency.
  - Evidence: README.md#Features
- **Time-to-First-Token (TTFT) Distribution**: Monitors response times for token generation.: **Time-to-First-Token (TTFT) Distribution**: Monitors response times for token generation.
  - Evidence: README.md#Features
- **Number of Running Requests**: Tracks the number of active requests per instance.: **Number of Running Requests**: Tracks the number of active requests per instance.
  - Evidence: README.md#Features
- **Number of Pending Requests**: Tracks requests waiting to be processed.: **Number of Pending Requests**: Tracks requests waiting to be processed.
  - Evidence: README.md#Features
- **GPU KV Usage Percent**: Monitors GPU KV cache usage.: **GPU KV Usage Percent**: Monitors GPU KV cache usage.
  - Evidence: README.md#Features
- **GPU KV Cache Hit Rate**: Displays the hit rate for the GPU KV cache.: **GPU KV Cache Hit Rate**: Displays the hit rate for the GPU KV cache.
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, Shell, Go, HCL, Smarty, Go Template, Makefile, Dockerfile, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: aiofiles, aiohttp, black, cel.dev/expr, fastapi, github.com/antlr4-go/antlr/v4, github.com/asaskevich/govalidator, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cenkalti/backoff/v4, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-task/slim-sprig/v3, github.com/gogo/protobuf, github.com/google/btree, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/inconshreveable/mousetrap, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pkg/errors, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stoewer/go-strcase, github.com/x448/float16, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, go.uber.org/automaxprocs, go.uber.org/multierr, go.uber.org/zap, golang.org/x/exp, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/yaml.v3, h11, httpcore, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/apiserver, k8s.io/client-go, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, kubernetes, numpy, opentelemetry-api, opentelemetry-exporter-otlp, opentelemetry-sdk, prometheus-client, psutil, python-multipart, pyyaml, sentry-sdk, sigs.k8s.io/apiserver-network-proxy/konnectivity-client, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml, uhashring, uvicorn, xxhash
- Build/package tools: Docker build configuration, Go module manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: operator/cmd/main.go, src/vllm_router/app.py, src/gateway_inference_extension/delete.sh, src/gateway_inference_extension/install.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/production-stack/blob/main/README.md
- README SHA: 86cb5d00ef09fec3249652d2e5dc5e5680786db9
- Manifests: pyproject.toml, docker/Dockerfile, docs/Makefile, operator/Dockerfile, operator/go.mod, operator/Makefile
- Sampled source files: operator/cmd/main.go, src/vllm_router/app.py, src/gateway_inference_extension/delete.sh, src/gateway_inference_extension/install.sh
- Git tree state: captured
- Evidence fingerprint: 84e9c9bb6af767b9683c6a6ccfd376ea6ef5054cd72dd50847cec70db5564e50

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
