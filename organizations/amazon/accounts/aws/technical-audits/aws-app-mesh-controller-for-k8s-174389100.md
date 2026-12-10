# aws/aws-app-mesh-controller-for-k8s

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-app-mesh-controller-for-k8s
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T12:59:39+00:00

## Project purpose

AWS App Mesh Controller For K8s is a controller to help manage App Mesh resources for a Kubernetes cluster and injecting sidecars to Kubernetes Pods. The controller watches custom resources for changes and reflects those changes into the App Mesh API. The controller maintains the custom resources (CRDs): meshes, virtualnodes, virtualrouters, virtualservices, virtualgateways and gatewayroutes. The custom resources map to App Mesh API objects.

## Why this project is used

A controller to help manage App Mesh resources for a Kubernetes cluster.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile, Go Template, Python, Mustache
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-xray-sdk, flask, github.com/AdaLogics/go-fuzz-headers, github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/asaskevich/govalidator, github.com/aws/aws-sdk-go, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/containerd/containerd, github.com/containerd/errdefs, github.com/containerd/log, github.com/containerd/platforms, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/distribution/reference, github.com/docker/cli, github.com/docker/distribution, github.com/docker/docker, github.com/docker/docker-credential-helpers, github.com/docker/go-connections, github.com/docker/go-metrics, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-gorp/gorp/v3, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-task/slim-sprig/v3, github.com/gobwas/glob, github.com/gogo/protobuf, github.com/golang/mock, github.com/golang/protobuf, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/pprof, github.com/google/shlex, github.com/google/uuid, github.com/gorilla/mux, github.com/gorilla/websocket, github.com/gosuri/uitable, github.com/gregjones/httpcache, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/huandu/xstrings, github.com/imdario/mergo, github.com/inconshreveable/mousetrap, github.com/jmespath/go-jmespath, github.com/jmoiron/sqlx, github.com/josharian/intern, github.com/json-iterator/go, github.com/klauspost/compress, github.com/lann/builder, github.com/lann/ps, github.com/lib/pq, github.com/liggitt/tabwriter, github.com/mailru/easyjson, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/mitchellh/copystructure, github.com/mitchellh/go-wordwrap, github.com/mitchellh/reflectwalk, github.com/moby/locker, github.com/moby/spdystream, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/mxk/go-flowrate, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/peterbourgon/diskv, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rubenv/sql-migrate, gunicorn
- Build/package tools: Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, mocks/apimachinery/pkg/conversion/mock_scope.go, mocks/aws-app-mesh-controller-for-k8s/pkg/cloudmap/mock_resource_manager.go, mocks/aws-app-mesh-controller-for-k8s/pkg/gatewayroute/mock_resource_manager.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/aws/aws-app-mesh-controller-for-k8s/blob/master/docs/README.md
- README SHA: 6c89eb7df9af9aecefbee59bff735ea9e788fdee
- Manifests: Dockerfile, go.mod, Makefile, test/integration/test_app/backend/Dockerfile, test/integration/test_app/backend/requirements.txt, test/integration/test_app/frontend/Dockerfile
- Sampled source files: main.go, mocks/apimachinery/pkg/conversion/mock_scope.go, mocks/aws-app-mesh-controller-for-k8s/pkg/cloudmap/mock_resource_manager.go, mocks/aws-app-mesh-controller-for-k8s/pkg/gatewayroute/mock_resource_manager.go
- Git tree state: captured
- Evidence fingerprint: 8fbb3e52a2c9c368f7aebfd8fdc0c038f74a25ceb26fb204d0edcfe1b1effab2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
