# kyma-project/gardener-syncer

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/gardener-syncer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T03:59:49+00:00

## Project purpose

Gardener Syncer Job is a Cronjob that regularly synchronizes the Seed data from Gardener System to Kyma Control Plane (KCP). The fetched Gardener Seed data for available cloud providers regions is stored inside a ConfigMap.

## Why this project is used

Gardener Syncer Job is a Cronjob that regularly synchronizes the Seed data from Gardener System to Kyma Control Plane (KCP). The fetched Gardener Seed data for available cloud providers regions is stored inside a ConfigMap.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Masterminds/semver/v3, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/elliotchance/orderedmap/v3, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fxamacker/cbor/v2, github.com/gardener/gardener, github.com/gardener/gardener/pkg/apis, github.com/gardener/oidc-webhook-authenticator, github.com/go-logr/logr, github.com/go-openapi/core/json, github.com/go-openapi/go-yaml, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/google/gnostic-models, github.com/google/uuid, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/json-iterator/go, github.com/kyma-project/infrastructure-manager, github.com/kyma-project/lifecycle-manager/api, github.com/kyma-project/registry-cache, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/pflag, github.com/stretchr/testify, github.com/x448/float16, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, pkg/convert.go, pkg/convert_test.go, pkg/fetch.go

## Setup and usage

- Installation and Configuration: The Gardener Syncer Job is installed and run as an ArgoCD application on KCP.
- Installation and Configuration: For more information about the Gardener Syncer Job installation and configuration, see the installation and configuration documentation.
- Usage: The Gardener Syncer Job runs periodically and fetches the current Seed data from the Gardener System. \
- Usage: The fetched data is stored in a ConfigMap named gardener-seeds-cache in the kcp-system namespace.
- Usage: The seed information, grouped as regions for all available cloud providers, is stored in the config map structured as follows:
- Usage: name: gardener-seeds-cache
- Usage: namespace: kcp-system
- Usage: You can check the status of the job by looking at the logs of the CronJob in the Kyma Control Plane. The job will log any errors encountered during the synchronization process.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/gardener-syncer/blob/main/README.md
- README SHA: a7083a42ae1af7b85a3621fa79a10521dec51b58
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/main.go, pkg/convert.go, pkg/convert_test.go, pkg/fetch.go
- Git tree state: captured
- Evidence fingerprint: d86f9495bd293345865c78444b9b5d3b91bc69558bfc8fbbbddec2e1c7a43964

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
