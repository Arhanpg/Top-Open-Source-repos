# kyma-project/kyma-environment-broker

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/kyma-environment-broker
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T08:00:00+00:00

## Project purpose

Kyma Environment Broker (KEB) is a component that allows you to provision SAP BTP, Kyma runtime in clusters provided by third-party providers. In the process, KEB first uses Kyma Infrastructure Manager (KIM) to create a cluster. Then, it uses Lifecycle Manager to install Kyma runtime in the cluster.

## Why this project is used

Kyma Environment Broker

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Shell, HTML, PLpgSQL, Makefile, Mustache, Dockerfile, JavaScript, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/compute/armcompute/v6, github.com/AzureAD/microsoft-authentication-library-for-go, github.com/BurntSushi/toml, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Microsoft/go-winio, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/distribution/reference, github.com/dlclark/regexp2, github.com/dlmiddlecote/sqlstats, github.com/docker/go-connections, github.com/docker/go-units, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/felixge/httpsnoop, github.com/fxamacker/cbor/v2, github.com/gardener/gardener/pkg/apis, github.com/go-co-op/gocron, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonname, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/gobwas/glob, github.com/gocraft/dbr, github.com/golang-jwt/jwt/v4, github.com/golang-jwt/jwt/v5, github.com/golang-migrate/migrate/v4, github.com/google/gnostic-models, github.com/google/uuid, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/huandu/xstrings, github.com/inconshreveable/mousetrap, github.com/jackc/pgerrcode, github.com/jackc/pgpassfile, github.com/jackc/pgservicefile, github.com/jackc/pgx/v5, github.com/jackc/puddle/v2, github.com/json-iterator/go, github.com/kennygrant/sanitize, github.com/kylelemons/godebug, github.com/kyma-project/infrastructure-manager, github.com/kyma-project/kyma-environment-broker, github.com/kyma-project/registry-cache, github.com/labstack/gommon, github.com/lib/pq, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mitchellh/copystructure, github.com/mitchellh/reflectwalk, github.com/moby/docker-image-spec, github.com/moby/moby/api, github.com/moby/moby/client, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/ory/hydra-maester, github.com/pivotal-cf/brokerapi/v12, github.com/pivotal-cf/brokerapi/v7, github.com/pkg/browser, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/spf13/pflag, github.com/stretchr/testify, github.com/thanhpk/randstr, github.com/vrischmann/envconfig, github.com/x448/float16, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0
- Build/package tools: Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/accountcleanup/main.go, cmd/broker/main.go, cmd/deprovisionretrigger/main.go, cmd/environmentscleanup/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/kyma-environment-broker/blob/main/README.md
- README SHA: 39c3bf29e03511616f458d5a20dbb442757a96e7
- Manifests: go.mod, Makefile, scripts/python/requirements.txt, testing/e2e/provisioning/Dockerfile, testing/e2e/provisioning/go.mod, testing/e2e/provisioning/Makefile
- Sampled source files: cmd/accountcleanup/main.go, cmd/broker/main.go, cmd/deprovisionretrigger/main.go, cmd/environmentscleanup/main.go
- Git tree state: captured
- Evidence fingerprint: 33985ef88d8489baa8dc18bf4c21028de5206bfdeecd2a41de8a4ed1155b6026

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
