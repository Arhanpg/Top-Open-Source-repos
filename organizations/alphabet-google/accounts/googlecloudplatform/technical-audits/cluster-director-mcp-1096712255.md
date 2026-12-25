# GoogleCloudPlatform/cluster-director-mcp

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cluster-director-mcp
- Default branch: release
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:45:29+00:00

## Project purpose

Interact with Cluster Director in natural language to use, monitor, maintain and benchmark your Clusters.

## Why this project is used

Interact with Cluster Director in natural language to use, monitor, maintain and benchmark your Clusters.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Bottleneck, PyPika, PyYAML, Pygments, SQLAlchemy, aiohappyeyeballs, aiohttp, aiosignal, annotated-types, anyio, attrs, backoff, bcrypt, build, cachetools, certifi, charset-normalizer, chromadb, click, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, coloredlogs, dataclasses-json, distro, docstring_parser, durationpy, filelock, flatbuffers, frozenlist, fsspec, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/inconshreveable/mousetrap, github.com/mark3labs/mcp-go, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/pflag, github.com/yosida95/uritemplate/v3, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, google-api-core, google-auth, google-cloud-aiplatform, google-cloud-bigquery, google-cloud-core, google-cloud-resource-manager, google-cloud-storage, google-crc32c, google-genai, google-resumable-media, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, googleapis-common-protos, greenlet, grpc-google-iam-v1, grpcio, grpcio-status, h11, hf-xet, httpcore, httptools, httpx, httpx-sse, huggingface_hub, humanfriendly, idna, importlib_metadata, importlib_resources, jsonpatch, jsonpointer, jsonschema, jsonschema-specifications, kubernetes, langchain, langchain-classic, langchain-community, langchain-core, langchain-google-vertexai, langchain-text-splitters, langgraph, langgraph-checkpoint, langgraph-prebuilt, langgraph-sdk, langsmith, markdown-it-py, marshmallow, mdurl, mmh3, mpmath, multidict, mypy_extensions, numexpr, numpy, oauthlib, onnxruntime, opentelemetry-api, opentelemetry-exporter-otlp-proto-common, opentelemetry-exporter-otlp-proto-grpc, opentelemetry-proto, opentelemetry-sdk, opentelemetry-semantic-conventions, orjson
- Build/package tools: Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, cmd/root.go, pkg/config/config.go, pkg/genericCore/genericCore.go

## Setup and usage

- Installation and Running Cluster Director MCP: Cluster Director MCP Server is intended to be used on Google Cloud Shell as a Gemini CLI extension.
- Installation and Running Cluster Director MCP: 1. Request the following IAM roles from the owner of your GCP project
- Installation and Running Cluster Director MCP: roles/compute.osLogin
- Installation and Running Cluster Director MCP: roles/iam.serviceAccountUser
- Installation and Running Cluster Director MCP: roles/compute.instanceAdmin.v1
- Installation and Running Cluster Director MCP: roles/iap.tunnelResourceAccessor
- Installation and Running Cluster Director MCP: 2. git clone https://github.com/GoogleCloudPlatform/cluster-director-mcp.git
- Installation and Running Cluster Director MCP: 3. Run gemini-cli with the necessary cluster-director-mcp extensions installed

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cluster-director-mcp/blob/release/README.md
- README SHA: b5b554c394918bd3c816c13f6d9a2f8f2d729ef9
- Manifests: go.mod, Makefile, regressions/requirements.txt, rag/localrag/requirements.txt
- Sampled source files: main.go, cmd/root.go, pkg/config/config.go, pkg/genericCore/genericCore.go
- Git tree state: captured
- Evidence fingerprint: 6d30f1715e3696d495335ab8384a1c4aaf88b268349ee11cb49d8277c935020d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
