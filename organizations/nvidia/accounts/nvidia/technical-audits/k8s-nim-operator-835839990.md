# NVIDIA/k8s-nim-operator

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/k8s-nim-operator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:44:04+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2024-2025 NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

An Operator for deployment and maintenance of NVIDIA NIMs and NeMo microservices in a Kubernetes environment.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, MDX, Jupyter Notebook, Shell, Jinja, Makefile, Dockerfile, Go Template, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/monitoring, cloud.google.com/go/storage, dario.cat/mergo, github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/Azure/azure-sdk-for-go/sdk/storage/azblob, github.com/Azure/go-ansiterm, github.com/AzureAD/microsoft-authentication-library-for-go, github.com/BurntSushi/toml, github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/Microsoft/go-winio, github.com/NVIDIA/k8s-test-infra, github.com/ProtonMail/go-crypto, github.com/antlr4-go/antlr/v4, github.com/asaskevich/govalidator, github.com/aws/aws-sdk-go, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/blendle/zapdriver, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/cloudflare/circl, github.com/cncf/xds/go, github.com/containerd/containerd, github.com/containerd/errdefs, github.com/containerd/log, github.com/containerd/platforms, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/distribution/distribution/v3, github.com/emicklei/go-restful/v3, github.com/emirpasic/gods, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-git/gcfg, github.com/go-git/go-billy/v5, github.com/go-git/go-git/v5, github.com/go-gorp/gorp/v3, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonname, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-playground/locales, github.com/go-playground/universal-translator, github.com/go-sql-driver/mysql, github.com/go-task/slim-sprig/v3, github.com/gobuffalo/flect, github.com/gobwas/glob, github.com/gogo/protobuf, github.com/golang-jwt/jwt/v5, github.com/golang/groupcache, github.com/google/btree, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/go-containerregistry, github.com/google/go-licenses/v2, github.com/google/gofuzz, github.com/google/licenseclassifier/v2, github.com/google/pprof, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/googleapis/google-cloud-go-testing, github.com/gorilla/websocket, github.com/gosuri/uitable, github.com/inconshreveable/mousetrap, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/otiai10/copy, github.com/sergi/go-diff, github.com/spf13/cobra, github.com/spf13/pflag, github.com/x448/float16, github.com/xlab/treeprint, go.opencensus.io
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, hack/docs-release/main.go, .agents/skills/nim-operator-install/scripts/validate-nim-operator-install.sh, .agents/skills/nim-operator-uninstall/scripts/validate-nim-operator-uninstall.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/k8s-nim-operator/blob/main/README.md
- README SHA: 7e22f0b04337f21fd2fcc2e66177b5ba9390b8fe
- Manifests: go.mod, Makefile, tools/go.mod, deployments/container/Dockerfile, deployments/container/Makefile, deployments/devel/Dockerfile
- Sampled source files: cmd/main.go, hack/docs-release/main.go, .agents/skills/nim-operator-install/scripts/validate-nim-operator-install.sh, .agents/skills/nim-operator-uninstall/scripts/validate-nim-operator-uninstall.sh
- Git tree state: captured
- Evidence fingerprint: fe3e0abb6bc3ec6db6a33fcb5d450b34385cd2c25ab3086fe1746598964c4d32

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
