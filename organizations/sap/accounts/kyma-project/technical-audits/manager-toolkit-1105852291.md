# kyma-project/manager-toolkit

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/manager-toolkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T10:58:30+00:00

## Project purpose

Manager toolkit collects common tools and utilities across Manager projects to streamline development and ensure consistency.

## Why this project is used

A set of reusable, unified reconciliation helpers

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/ProtonMail/go-crypto, github.com/asaskevich/govalidator, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/cloudflare/circl, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/fatih/color, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-gorp/gorp/v3, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/gobwas/glob, github.com/google/btree, github.com/google/gnostic-models, github.com/google/uuid, github.com/gosuri/uitable, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/huandu/xstrings, github.com/inconshreveable/mousetrap, github.com/jmoiron/sqlx, github.com/json-iterator/go, github.com/kr/pretty, github.com/kyma-project/manager-toolkit/installation/base, github.com/lann/builder, github.com/lann/ps, github.com/lib/pq, github.com/liggitt/tabwriter, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/mitchellh/copystructure, github.com/mitchellh/go-wordwrap, github.com/mitchellh/reflectwalk, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/peterbourgon/diskv, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rogpeppe/go-internal, github.com/rubenv/sql-migrate, github.com/russross/blackfriday/v2, github.com/santhosh-tekuri/jsonschema/v6, github.com/shopspring/decimal, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/vrischmann/envconfig, github.com/x448/float16, github.com/xlab/treeprint, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/protobuf, gopkg.in/check.v1, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/actions/test-rbac-propagation/main.go, installation/base/annotation/disclaimer.go, installation/base/annotation/disclaimer_test.go, installation/base/resource/delete.go

## Setup and usage

- Installation: > Explain the steps to install your project. If there are multiple installation options, mention the recommended one and include others in a separate document. Create an ordered list for each installation task.
- Installation: > If it is an example README.md, describe how to build, run locally, and deploy the example. Format the example as code blocks and specify the language, highlighting where possible. Explain how you can validate that the example ran successfully. For example, define the expected output or commands to run which check a successful deployment.
- Installation: > Add subsections (H3) for better readability.
- Usage: > Explain how to use the project. You can create multiple subsections (H3). Include the instructions or provide links to the related documentation.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/manager-toolkit/blob/main/README.md
- README SHA: fa4a7e8722b89117b9ded3c58f39b231340bae53
- Manifests: go.mod, logging/go.mod, installation/base/go.mod, installation/chart/go.mod, .github/actions/test-rbac-propagation/go.mod
- Sampled source files: .github/actions/test-rbac-propagation/main.go, installation/base/annotation/disclaimer.go, installation/base/annotation/disclaimer_test.go, installation/base/resource/delete.go
- Git tree state: captured
- Evidence fingerprint: 18b4111360cbd7ade4def07a05a809c56118841ba18d7478f91ae7b3b2eb57c8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
