# awslabs/eks-node-viewer

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/eks-node-viewer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:32:32+00:00

## Project purpose

eks-node-viewer is a tool for visualizing dynamic node usage within a cluster. It was originally developed as an internal tool at AWS for demonstrating consolidation with Karpenter. It displays the scheduled pod resource requests vs the allocatable capacity on the node. It *does not* look at the actual pod resource usage.

## Why this project is used

EKS Node Viewer

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Go Template, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/pricing, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/awslabs/operatorpkg, github.com/aymanbagabas/go-osc52/v2, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/charmbracelet/bubbles, github.com/charmbracelet/bubbletea, github.com/charmbracelet/colorprofile, github.com/charmbracelet/harmonica, github.com/charmbracelet/lipgloss, github.com/charmbracelet/x/ansi, github.com/charmbracelet/x/cellbuf, github.com/charmbracelet/x/term, github.com/clipperhouse/displaywidth, github.com/clipperhouse/stringish, github.com/clipperhouse/uax29/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/erikgeiser/coninput, github.com/evanphx/json-patch/v5, github.com/facette/natsort, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/google/gnostic-models, github.com/google/uuid, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/lucasb-eyer/go-colorful, github.com/mattn/go-isatty, github.com/mattn/go-localereader, github.com/mattn/go-runewidth, github.com/mitchellh/hashstructure/v2, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/muesli/ansi, github.com/muesli/cancelreader, github.com/muesli/termenv, github.com/munnerz/goautoneg, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rivo/uniseg, github.com/robfig/cron/v3, github.com/samber/lo, github.com/spf13/cobra, github.com/spf13/pflag, github.com/x448/float16, github.com/xo/terminfo, go.uber.org/multierr, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, gomodules.xyz/jsonpatch/v2, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/component-base, k8s.io/component-helpers
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/eks-node-viewer/main.go, cmd/eks-node-viewer/flag.go, pkg/aws/pricing.go, pkg/aws/zz_generated_aws.pricing.go

## Setup and usage

- Usage: eks-node-viewer is a tool for visualizing dynamic node usage within a cluster. It was originally developed as an internal tool at AWS for demonstrating consolidation with Karpenter. It displays the scheduled pod resource requests vs the allocatable capacity on the node. It *does not* look at the actual pod resource usage.
- Usage: Usage of ./eks-node-viewer:
- Usage: Show the Open Source Attribution
- Usage: Name of the kubernetes context to use
- Usage: Disable pricing lookups
- Usage: A comma separated set of extra node labels to display
- Usage: Absolute path to the kubeconfig file (default "~/.kube/config")
- Usage: -node-selector string

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/eks-node-viewer/blob/main/README.md
- README SHA: d5f52d14cf5151010b5dbe7c9322df2b8cfb6b9d
- Manifests: go.mod, Makefile
- Sampled source files: cmd/eks-node-viewer/main.go, cmd/eks-node-viewer/flag.go, pkg/aws/pricing.go, pkg/aws/zz_generated_aws.pricing.go
- Git tree state: captured
- Evidence fingerprint: 56bee795ce32521b9cd1d77e46f087b5d2933424cc76d84d3631d6b0e17f28b2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
