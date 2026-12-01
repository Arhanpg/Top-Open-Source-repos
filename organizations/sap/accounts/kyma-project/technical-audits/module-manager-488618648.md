# kyma-project/module-manager

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/module-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:08:05+00:00

## Project purpose

Module Manager plays an important part in the modularization ecosystem to handle installation of resources from Control Plane to runtime clusters. As a meta-controller, it manages the entire installation lifecycle of individual modules from installation, upgrades to cleanup. For more information, see the architecture summary.

## Why this project is used

Module Manager plays an important part in the modularization ecosystem to handle installation of resources from Control Plane to runtime clusters. As a meta-controller, it manages the entire installation lifecycle of individual modules from installation, upgrades to cleanup. For more information, see the architecture summary.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Smarty, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/asaskevich/govalidator, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/containerd/containerd, github.com/containerd/stargz-snapshotter/estargz, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/docker/cli, github.com/docker/distribution, github.com/docker/docker, github.com/docker/docker-credential-helpers, github.com/docker/go-connections, github.com/docker/go-metrics, github.com/docker/go-units, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/fatih/color, github.com/fsnotify/fsnotify, github.com/go-errors/errors, github.com/go-gorp/gorp/v3, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gobwas/glob, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/golang/mock, github.com/golang/protobuf, github.com/google/btree, github.com/google/gnostic, github.com/google/go-cmp, github.com/google/go-containerregistry, github.com/google/go-containerregistry/pkg/authn/kubernetes, github.com/google/gofuzz, github.com/google/shlex, github.com/google/uuid, github.com/gorilla/mux, github.com/gosuri/uitable, github.com/gregjones/httpcache, github.com/huandu/xstrings, github.com/iancoleman/orderedmap, github.com/imdario/mergo, github.com/inconshreveable/mousetrap, github.com/invopop/jsonschema, github.com/jellydator/ttlcache/v3, github.com/jmoiron/sqlx, github.com/josharian/intern, github.com/json-iterator/go, github.com/klauspost/compress, github.com/kyma-project/runtime-watcher/listener, github.com/lann/builder, github.com/lann/ps, github.com/lib/pq, github.com/liggitt/tabwriter, github.com/mailru/easyjson, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/matttproud/golang_protobuf_extensions, github.com/mitchellh/copystructure, github.com/mitchellh/go-homedir, github.com/mitchellh/go-wordwrap, github.com/mitchellh/reflectwalk, github.com/moby/locker, github.com/moby/spdystream, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/morikuni/aec, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/peterbourgon/diskv, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rivo/uniseg, github.com/rubenv/sql-migrate, github.com/russross/blackfriday/v2, github.com/shopspring/decimal, github.com/sirupsen/logrus, github.com/spf13/cast, github.com/spf13/pflag, go.uber.org/zap, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/appengine, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, pkg/client/client_proxy.go, pkg/client/factory.go, pkg/client/kube_factory_proxy.go

## Setup and usage

- Sample usage: // Sample usage of chart installation via local chart path
- Sample usage: "k8s.io/client-go/rest"
- Sample usage: "sigs.k8s.io/controller-runtime/pkg/client"
- Sample usage: "github.com/kyma-project/module-manager/pkg/manifest"
- Sample usage: "github.com/kyma-project/module-manager/pkg/types"
- Sample usage: "github.com/kyma-project/module-manager/pkg/custom"
- Sample usage: "k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
- Sample usage: var restConfig *rest.Config

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/module-manager/blob/main/README.md
- README SHA: 33b3148f1081e069cb267be8cb5fa4d6af4bc4bc
- Manifests: Dockerfile, go.mod, Makefile, tests/smoke/go.mod, tests/smoke/Makefile
- Sampled source files: main.go, pkg/client/client_proxy.go, pkg/client/factory.go, pkg/client/kube_factory_proxy.go
- Git tree state: captured
- Evidence fingerprint: 5fd281c493b8d11b9457bd45bb8ded881723ef7ebd40160ad92666845ae90656

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
