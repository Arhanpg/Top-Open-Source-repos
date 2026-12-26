# NVIDIA/fleet-intelligence-client

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/fleet-intelligence-client
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:21:20+00:00

## Project purpose

nvfleetint provides command-line and Go interfaces to NVIDIA Fleet Intelligence.

## Why this project is used

nvfleetint provides command-line and Go interfaces to NVIDIA Fleet Intelligence.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Python, PowerShell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/apapsch/go-jsonmerge/v2, github.com/asaskevich/govalidator, github.com/blang/semver, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/coreos/go-oidc/v3, github.com/cyberphone/json-canonicalization, github.com/digitorus/pkcs7, github.com/digitorus/timestamp, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-openapi/analysis, github.com/go-openapi/errors, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/loads, github.com/go-openapi/runtime, github.com/go-openapi/runtime/server-middleware, github.com/go-openapi/spec, github.com/go-openapi/strfmt, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonname, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-openapi/validate, github.com/go-viper/mapstructure/v2, github.com/google/certificate-transparency-go, github.com/google/go-containerregistry, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-retryablehttp, github.com/in-toto/attestation, github.com/in-toto/in-toto-golang, github.com/inconshreveable/mousetrap, github.com/jedisct1/go-minisign, github.com/oapi-codegen/runtime, github.com/oklog/ulid/v2, github.com/opencontainers/go-digest, github.com/pkg/browser, github.com/pkg/errors, github.com/sassoftware/relic, github.com/secure-systems-lab/go-securesystemslib, github.com/shibumi/go-pathspec, github.com/sigstore/protobuf-specs, github.com/sigstore/rekor, github.com/sigstore/rekor-tiles/v2, github.com/sigstore/sigstore, github.com/sigstore/sigstore-go, github.com/sigstore/timestamp-authority/v2, github.com/spf13/cobra, github.com/spf13/pflag, github.com/theupdateframework/go-tuf, github.com/theupdateframework/go-tuf/v2, github.com/transparency-dev/formats, github.com/transparency-dev/merkle, github.com/youmark/pkcs8, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, k8s.io/klog/v2
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/nvfleetint/main.go, cmd/nvfleetint/main_test.go, cmd/nvfleetint/name_search_test.go, cmd/nvfleetint/root.go

## Setup and usage

- Quick Start: Choose an NGC API key:
- Quick Start: programmatic integrations.
- Quick Start: nvfleetint auth add # prompts for the API key and API URL
- Quick Start: auth add reads the API key from stdin rather than a flag.
- Quick Start: Credentials are stored in named profiles; with no name, auth add uses one
- Quick Start: called default, so single-tenant setup is the one command above. To work
- Quick Start: against several tenants or endpoints, name them: add more with nvfleetint auth
- Quick Start: add , switch the default with nvfleetint auth use , and select one

## Limitations and caveats

- Security: Report vulnerabilities through the security policy.

## Evidence and provenance

- README: https://github.com/NVIDIA/fleet-intelligence-client/blob/main/README.md
- README SHA: 801af9c6ffd48048b16c3266f18f03968527aad2
- Manifests: go.mod, Makefile
- Sampled source files: cmd/nvfleetint/main.go, cmd/nvfleetint/main_test.go, cmd/nvfleetint/name_search_test.go, cmd/nvfleetint/root.go
- Git tree state: captured
- Evidence fingerprint: fbe8db4254f54fd8660a111c91dc57e09691fb8142a3fa01f1374b5b9903fc53

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
