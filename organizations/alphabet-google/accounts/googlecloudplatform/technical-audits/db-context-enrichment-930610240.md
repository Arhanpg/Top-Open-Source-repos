# GoogleCloudPlatform/db-context-enrichment

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/db-context-enrichment
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T20:52:35+00:00

## Project purpose

The **Context Engineering Agent** is an AI coding agent plugin designed to run in developer agent harnesses (such as Claude Code, Antigravity, or Gemini CLI). It generates, evaluates, and iteratively tunes tailored context artifacts (ContextSets comprising Templates, Facets, and Value Searches) to enrich database schemas for **Gemini Data Analytics's data agent developer platform tools**, supporting both **relational SQL** and **Graph Query Language (GQL)** across AlloyDB, Cloud SQL (PostgreSQL / MySQL), and Cloud Spanner (GoogleSQL, Spanner Graph, and PostgreSQL).

## Why this project is used

A context engineering agent designed to generate, manage, and optimize structured context sets from your database schemas. It bridges the gap between Large Language Models (LLMs) and databases by compiling, evaluating, and maintaining the precise operational context needed for highly accurate natural language-to-SQL query generation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Go, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/ai, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/cloudsqlconn, cloud.google.com/go/compute/metadata, cloud.google.com/go/longrunning, fastmcp, filippo.io/edwards25519, github.com/DATA-DOG/go-sqlmock, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/denisenkom/go-mssqldb, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-sql-driver/mysql, github.com/golang-sql/civil, github.com/golang-sql/sqlexp, github.com/golang/groupcache, github.com/google/generative-ai-go, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/inconshreveable/mousetrap, github.com/jackc/pgpassfile, github.com/jackc/pgservicefile, github.com/jackc/pgx/v5, github.com/jackc/puddle/v2, github.com/lib/pq, github.com/pmezard/go-difflib, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/objx, github.com/stretchr/testify, go.opencensus.io, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google-cloud-geminidataanalytics, google-genai, google.golang.org/api, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3, toolbox-core
- Build/package tools: Go module manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/google/cloud/db_context_enrichment/main.py, evals/eval-dataset-gen/workspace_resolve_biz_rule_shift/app_data/app.py, legacy/go-enricher/main.go, legacy/go-enricher/cmd/add_comments.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/db-context-enrichment/blob/main/README.md
- README SHA: 7904f5feb1229dbe7bcc48c6569194b1f72f43e3
- Manifests: pyproject.toml, legacy/go-enricher/go.mod, legacy/go-enricher/Makefile
- Sampled source files: src/google/cloud/db_context_enrichment/main.py, evals/eval-dataset-gen/workspace_resolve_biz_rule_shift/app_data/app.py, legacy/go-enricher/main.go, legacy/go-enricher/cmd/add_comments.go
- Git tree state: captured
- Evidence fingerprint: 4d0496f70cc25bf96ea5a43525a119f3cabf4ffdf5684c81f2aaee6a2b501194

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
