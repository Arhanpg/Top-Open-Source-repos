# aws-controllers-k8s/elasticsearchservice-controller

- Company: Amazon
- Account: aws-controllers-k8s
- Repository: https://github.com/aws-controllers-k8s/elasticsearchservice-controller
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:07:26+00:00

## Project purpose

Further development has moved to aws-controllers-k8s/opensearchservice-controller. This controller is no longer being actively developed.

## Why this project is used

⚠️ Deprecated - ACK service controller for Amazon Elasticsearch Service (AES)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Smarty, Makefile, Go
- Frameworks/libraries: Unknown / not established
- Dependency names: acktest, github.com/aws-controllers-k8s/runtime, github.com/aws/aws-sdk-go, github.com/go-logr/logr, github.com/spf13/pflag, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, sigs.k8s.io/controller-runtime
- Build/package tools: Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/controller/main.go, pkg/resource/elasticsearch_domain/delta.go, pkg/resource/elasticsearch_domain/descriptor.go, pkg/resource/elasticsearch_domain/identifiers.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-controllers-k8s/elasticsearchservice-controller/blob/main/README.md
- README SHA: 1ff4d31050a3e4d3dbe95cf7135711f09d59f687
- Manifests: go.mod, Makefile, test/e2e/requirements.txt
- Sampled source files: cmd/controller/main.go, pkg/resource/elasticsearch_domain/delta.go, pkg/resource/elasticsearch_domain/descriptor.go, pkg/resource/elasticsearch_domain/identifiers.go
- Git tree state: captured
- Evidence fingerprint: d3ac20d61115b8f3ac1c4a777df444d62ce6bb1d32d5fab93ec12faf267dd25f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
