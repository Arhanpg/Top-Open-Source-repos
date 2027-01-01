# GoogleCloudPlatform/dpi-accelerator-beckn-onix

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dpi-accelerator-beckn-onix
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:04:07+00:00

## Project purpose

> [!WARNING] > **DEPRECATED / ARCHIVED:** This repository (dpi-accelerator-beckn-onix and onix_installer) is deprecated, no longer maintained, and no longer in use. Do not deploy or use this code in production.

## Why this project is used

> [!WARNING] > **DEPRECATED / ARCHIVED:** This repository (dpi-accelerator-beckn-onix and onix_installer) is deprecated, no longer maintained, and no longer in use. Do not deploy or use this code in production.

## Core features

- **Automated Deployment**: A simple, UI-driven workflow to get a full Beckn network running in minutes.: **Automated Deployment**: A simple, UI-driven workflow to get a full Beckn network running in minutes.
  - Evidence: README.md#Key Features
- **Extensible Architecture**: A plugin-based system for adapters allows for custom logic and integrations.: **Extensible Architecture**: A plugin-based system for adapters allows for custom logic and integrations.
  - Evidence: README.md#Key Features
- **Cloud Native**: Designed to run on Google Cloud, leveraging services like GKE, Cloud SQL, and Pub/Sub.: **Cloud Native**: Designed to run on Google Cloud, leveraging services like GKE, Cloud SQL, and Pub/Sub.
  - Evidence: README.md#Key Features
- **Google Cloud Armor Integration** : Optional security policies for IP Rate Limiting, and OWASP Top 10 evaluation.: **Google Cloud Armor Integration** : Optional security policies for IP Rate Limiting, and OWASP Top 10 evaluation.
  - Evidence: README.md#Security Features (Cloud Armor & Outbound Proxy)
- **(Recommended) Outbound OIDC Auth** : To secure all BECKN requests from the ONIX-Adapter (deployed in GKE) to client applications.: **(Recommended) Outbound OIDC Auth** : To secure all BECKN requests from the ONIX-Adapter (deployed in GKE) to client applications.
  - Evidence: README.md#Security Features (Cloud Armor & Outbound Proxy)
- **(Recommended) Inbound Auth** : To secure all API calls from client services to ONIX.: **(Recommended) Inbound Auth** : To secure all API calls from client services to ONIX.
  - Evidence: README.md#Security Features (Cloud Armor & Outbound Proxy)

## Technology stack

- Languages: Go, TypeScript, Python, HCL, Shell, HTML, CSS, Jinja, PLpgSQL, Go Template, JavaScript, Makefile, Smarty
- Frameworks/libraries: Unknown / not established
- Dependency names: @angular/animations, @angular/build, @angular/cdk, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/material, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router, @types/jasmine, @types/js-yaml, absl-py, annotated-types, anyio, cel.dev/expr, certifi, cffi, charset-normalizer, click, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/cloudsqlconn, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/monitoring, cloud.google.com/go/pubsub, cloud.google.com/go/secretmanager, cloud.google.com/go/storage, cryptography, dario.cat/mergo, fastapi, github.com/DATA-DOG/go-sqlmock, github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/Microsoft/go-winio, github.com/ProtonMail/go-crypto, github.com/alicebob/miniredis/v2, github.com/beckn-one/beckn-onix, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/cloudflare/circl, github.com/cncf/xds/go, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/dgryski/go-rendezvous, github.com/doug-martin/goqu/v9, github.com/emirpasic/gods, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/felixge/httpsnoop, github.com/go-chi/chi/v5, github.com/go-git/gcfg, github.com/go-git/go-billy/v5, github.com/go-git/go-git/v5, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang/groupcache, github.com/google/go-cmp, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-retryablehttp, github.com/inconshreveable/mousetrap, github.com/jackc/pgpassfile, github.com/jackc/pgservicefile, github.com/jackc/pgx/v5, github.com/jackc/puddle/v2, github.com/jbenet/go-context, github.com/jmoiron/sqlx, github.com/kevinburke/ssh_config, github.com/lib/pq, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/matttproud/golang_protobuf_extensions/v2, github.com/pjbgf/sha1cd, github.com/planetscale/vtprotobuf, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/redis/go-redis/v9, github.com/rs/zerolog, github.com/sergi/go-diff, github.com/skeema/knownhosts, github.com/spf13/cobra, github.com/spf13/pflag, github.com/spiffe/go-spiffe/v2, github.com/stretchr/testify, github.com/xanzy/ssh-agent, github.com/yuin/gopher-lua, go.einride.tech/aip, go.opencensus.io, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/detectors/gcp, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/prometheus, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google-api-core
- Build/package tools: Go module manifest, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/admin/main.go, cmd/gateway/main.go, cmd/onixctl/main.go, cmd/registry/main.go

## Setup and usage

- Getting Started: The recommended way to deploy Onix is through the UI-based Onix installer. For detailed prerequisites and instructions, please refer to the **Onix Installer README**.

## Limitations and caveats

- Security Features (Cloud Armor & Outbound Proxy): The installer supports advanced security configurations for the runtime environment:
- Security Features (Cloud Armor & Outbound Proxy): - **Google Cloud Armor Integration** : Optional security policies for IP Rate Limiting, and OWASP Top 10 evaluation.
- Security Features (Cloud Armor & Outbound Proxy): - **(Recommended) Outbound OIDC Auth** : To secure all BECKN requests from the ONIX-Adapter (deployed in GKE) to client applications.
- Security Features (Cloud Armor & Outbound Proxy): - **(Recommended) Inbound Auth** : To secure all API calls from client services to ONIX.
- Security and Authentication: This section provides code snippets for integrating with DPI Beckn-ONIX authentication mechanisms (Inbound and Outbound).

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dpi-accelerator-beckn-onix/blob/main/README.md
- README SHA: 42a9e15610abe4a5c65aa761458ec08447b9b396
- Manifests: go.mod, deploy/onix_installer/makefile, deploy/onix_installer/backend/requirements.txt, deploy/onix_installer/frontend/package.json
- Sampled source files: cmd/admin/main.go, cmd/gateway/main.go, cmd/onixctl/main.go, cmd/registry/main.go
- Git tree state: captured
- Evidence fingerprint: 4645434d514f80a5c0c9fa97d68e2afe6c2aa3774d64a2030b4fa3b970e587de

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
