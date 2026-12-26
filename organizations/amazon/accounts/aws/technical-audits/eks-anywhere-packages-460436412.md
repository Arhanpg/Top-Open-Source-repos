# aws/eks-anywhere-packages

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/eks-anywhere-packages
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:12:07+00:00

## Project purpose

**Build status:**

## Why this project is used

**Build status:**

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Python, Makefile, Go Template, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/asaskevich/govalidator, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/containerd/containerd, github.com/containerd/errdefs, github.com/containerd/log, github.com/containerd/platforms, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/docker/cli, github.com/docker/docker-credential-helpers, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/fatih/color, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-gorp/gorp/v3, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gobwas/glob, github.com/gogo/protobuf, github.com/golang/mock, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/shlex, github.com/google/uuid, github.com/gorilla/websocket, github.com/gosuri/uitable, github.com/gregjones/httpcache, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/hashicorp/hcl, github.com/huandu/xstrings, github.com/inconshreveable/mousetrap, github.com/itchyny/gojq, github.com/itchyny/timefmt-go, github.com/jmespath/go-jmespath, github.com/jmoiron/sqlx, github.com/joho/godotenv, github.com/josharian/intern, github.com/json-iterator/go, github.com/klauspost/compress, github.com/kr/pretty, github.com/lann/builder, github.com/lann/ps, github.com/lib/pq, github.com/liggitt/tabwriter, github.com/magiconair/properties, github.com/mailru/easyjson, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/mitchellh/copystructure, github.com/mitchellh/go-ps, github.com/mitchellh/go-wordwrap, github.com/mitchellh/mapstructure, github.com/mitchellh/reflectwalk, github.com/moby/spdystream, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/mxk/go-flowrate, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pelletier/go-toml, github.com/pelletier/go-toml/v2, github.com/peterbourgon/diskv, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/stretchr/testify, github.com/x448/float16, golang.org/x/mod, golang.org/x/net, golang.org/x/sys, gopkg.in/check.v1, gopkg.in/yaml.v3, k8s.io/apimachinery, k8s.io/klog/v2, sigs.k8s.io/json, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: credentialproviderpackage/cmd/aws-credential-provider/main.go, ecrtokenrefresher/cmd/ecr-token-refresher/main.go, generatebundlefile/main.go, main.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: If you discover a potential security issue in this project, or think you may
- Security: have discovered a security issue, we ask that you notify AWS Security via our
- Security: vulnerability reporting page.
- Security: Please do **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/eks-anywhere-packages/blob/main/README.md
- README SHA: a007e09d622860885061d920cd1b26bebc6f6fdf
- Manifests: Dockerfile, go.mod, Makefile, credentialproviderpackage/Dockerfile, credentialproviderpackage/go.mod, credentialproviderpackage/Makefile
- Sampled source files: credentialproviderpackage/cmd/aws-credential-provider/main.go, ecrtokenrefresher/cmd/ecr-token-refresher/main.go, generatebundlefile/main.go, main.go
- Git tree state: captured
- Evidence fingerprint: dec8272c6e14bf69097180e27272b3cea7b45fdbeba42dcd960e35497635e63b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
