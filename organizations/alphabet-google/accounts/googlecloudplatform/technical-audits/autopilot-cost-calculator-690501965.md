# GoogleCloudPlatform/autopilot-cost-calculator

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/autopilot-cost-calculator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:03:57+00:00

## Project purpose

***

## Why this project is used

***

## Core features

- **Modern Terminal UI**: Rich CLI output with Google Cloud palette, KPI summary cards, badges for compute classes, and structured breakdown tables powered by Cha: **Modern Terminal UI**: Rich CLI output with Google Cloud palette, KPI summary cards, badges for compute classes, and structured breakdown tables powered by Charm Lipgloss.
  - Evidence: README.md#Features
- **Commitment Discounts**: Automatic calculation of 1-Year (20% CUD) and 3-Year (45% CUD) committed use discounts and projected monthly savings.: **Commitment Discounts**: Automatic calculation of 1-Year (20% CUD) and 3-Year (45% CUD) committed use discounts and projected monthly savings.
  - Evidence: README.md#Features
- **Spot & Accelerator Support**: Automatic detection and separate pricing for Spot instances and GPU accelerators (NVIDIA T4, L4, A100, H100).: **Spot & Accelerator Support**: Automatic detection and separate pricing for Spot instances and GPU accelerators (NVIDIA T4, L4, A100, H100).
  - Evidence: README.md#Features
- **Multiple Export Formats**: Export full cost breakdowns to **JSON**, **CSV** (for spreadsheets), or **Markdown** (for documentation/PRs).: **Multiple Export Formats**: Export full cost breakdowns to **JSON**, **CSV** (for spreadsheets), or **Markdown** (for documentation/PRs).
  - Evidence: README.md#Features
- **Zero-Config Standalone Binary**: Embedded default configuration with fallback support; runs anywhere without external file dependencies.: **Zero-Config Standalone Binary**: Embedded default configuration with fallback support; runs anywhere without external file dependencies.
  - Evidence: README.md#Features
- **Interactive Demo Mode**: Preview and test the tool instantly without GCP credentials using --demo.: **Interactive Demo Mode**: Preview and test the tool instantly without GCP credentials using --demo.
  - Evidence: README.md#Features

## Technology stack

- Languages: Go
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, github.com/aymanbagabas/go-osc52/v2, github.com/aymanbagabas/go-udiff, github.com/cespare/xxhash/v2, github.com/charmbracelet/colorprofile, github.com/charmbracelet/lipgloss, github.com/charmbracelet/x/ansi, github.com/charmbracelet/x/cellbuf, github.com/charmbracelet/x/exp/golden, github.com/charmbracelet/x/term, github.com/clipperhouse/displaywidth, github.com/clipperhouse/uax29/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/felixge/httpsnoop, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gogo/protobuf, github.com/golang/protobuf, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/imdario/mergo, github.com/josharian/intern, github.com/json-iterator/go, github.com/lucasb-eyer/go-colorful, github.com/mailru/easyjson, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/muesli/termenv, github.com/munnerz/goautoneg, github.com/rivo/uniseg, github.com/spf13/pflag, github.com/x448/float16, github.com/xo/terminfo, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/ini.v1, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/metrics, k8s.io/utils, sigs.k8s.io/json, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, calculator/calculator.go, calculator/pricing.go, cluster/cluster.go

## Setup and usage

- Installation & Building: Prerequisites: Go (1.23 or newer).
- Usage: Before running the tool against a live cluster, make sure you have the gcloud CLI installed and configured.
- Usage: 1. **Enable Cloud Billing API on your project:**
- Usage: https://console.cloud.google.com/apis/api/cloudbilling.googleapis.com/metrics?project=PROJECT_NAME
- Usage: 2. **Authenticate with GCP:**
- Usage: gcloud auth application-default login
- Usage: 3. **Get credentials for your target GKE cluster:**
- Usage: gcloud container clusters get-credentials CLUSTER_NAME --zone ZONE --project PROJECT_NAME

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/autopilot-cost-calculator/blob/main/README.md
- README SHA: 39c03c2c1cf3d5c25fd0cfdd3eadfdf4ac381890
- Manifests: go.mod
- Sampled source files: main.go, calculator/calculator.go, calculator/pricing.go, cluster/cluster.go
- Git tree state: captured
- Evidence fingerprint: fb9922e26d4e067c6b84f08d1895ef9d1059c115681c54e656b67ca62c36e874

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
