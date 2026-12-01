# kyma-project/kyma-companion-manager

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/kyma-companion-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:09:58+00:00

## Project purpose

Kyma Companion Manager is a standard Kubernetes operator that observes the state of companion resources and reconciles their state according to the desired state. It uses Controllers, which provide a reconcile function responsible for synchronizing resources until the desired state is reached in the cluster.

## Why this project is used

Kyma Companion Manager operator, which will manage the deployments of the Kyma Companion and its components components. The manager should facilitate the Companion Custom Resource (CR) to handle HANA Vector DB, Redis, and AI-Core secrets.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/avast/retry-go/v3, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/chigopher/pathlib, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-task/slim-sprig, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/pprof, github.com/google/uuid, github.com/hashicorp/hcl, github.com/huandu/xstrings, github.com/iancoleman/strcase, github.com/imdario/mergo, github.com/inconshreveable/mousetrap, github.com/jinzhu/copier, github.com/josharian/intern, github.com/json-iterator/go, github.com/kelseyhightower/envconfig, github.com/magiconair/properties, github.com/mailru/easyjson, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/matttproud/golang_protobuf_extensions, github.com/mitchellh/go-homedir, github.com/mitchellh/mapstructure, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pelletier/go-toml/v2, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rs/zerolog, github.com/spf13/afero, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/jwalterweatherman, github.com/spf13/pflag, github.com/spf13/viper, github.com/stretchr/objx, github.com/stretchr/testify, github.com/subosito/gotenv, github.com/vektra/mockery/v2, go.uber.org/multierr, go.uber.org/zap, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/appengine, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/ini.v1, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, pkg/env/config.go, pkg/env/config_test.go, pkg/equality/equality.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/kyma-companion-manager/blob/main/README.md
- README SHA: 3751407042a5381eb525bc5f38dafc83069d8618
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/main.go, pkg/env/config.go, pkg/env/config_test.go, pkg/equality/equality.go
- Git tree state: captured
- Evidence fingerprint: e7a2ef35c2412e0b9e75258dcc0e46a6c4267ce973f76088da726b2f700bba7c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
