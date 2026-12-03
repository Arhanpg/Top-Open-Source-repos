---
repository: milvus-io/milvus
url: https://github.com/milvus-io/milvus
category: rag-knowledge-systems
subcategory: vector-databases
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, go.mod and Apache-2.0 LICENSE inspected
---

# milvus-io/milvus

**GitHub:** [https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus)  
**Category:** RAG and knowledge systems / distributed vector database  
**Default branch:** `master`  
**Audit status:** Manual static review of the Go/C++ vector database, dependency architecture, deployment modes and license. No Milvus cluster, vector collection or benchmark was deployed.

## Technology stack

- **Primary languages:** Go and C++.
- **Go module:** Root `go.mod` declares Go 1.26.11.
- **Architecture:** Distributed, Kubernetes-native service architecture with a standalone mode and a lightweight Milvus Lite option.
- **Supporting infrastructure:** Dependencies include etcd, object storage clients, Pulsar, gRPC, Prometheus/OpenTelemetry and cloud-storage integrations.
- **Acceleration:** README describes CPU and GPU hardware acceleration.
- **License:** Apache-2.0.

## Core features

- Stores and indexes embeddings for large-scale similarity search.
- Supports vector search over text, images and other unstructured/multimodal data.
- Offers distributed deployments that scale horizontally, plus standalone and Lite modes for smaller environments.
- Provides real-time data ingestion/update paths and search over large vector collections.
- Integrates with common AI application and RAG frameworks through clients and APIs.
- Provides deployment manifests and container/Kubernetes-oriented operations.

## Why and how it is useful

Milvus is useful for AI systems that need a dedicated vector database for large embedding collections, high-throughput similarity search and horizontally scalable retrieval. It supports the vector retrieval layer for RAG, semantic search, image retrieval and recommendation systems, while its standalone/Lite modes can support development and smaller deployments.

## Evidence and verification status

- [Upstream README](https://github.com/milvus-io/milvus/blob/master/README.md)
- [Go module](https://github.com/milvus-io/milvus/blob/master/go.mod)
- [LICENSE](https://github.com/milvus-io/milvus/blob/master/LICENSE)
- [Official documentation](https://milvus.io/docs)
- Verified: Go version, Go/C++ implementation, distributed/Kubernetes-native positioning, standalone/Lite modes, acceleration statements and Apache-2.0 license.
- **Deployment caveat:** Distributed Milvus relies on supporting components such as metadata, object storage and message/streaming infrastructure. The operational complexity differs significantly between Lite, standalone and distributed modes.
- **Benchmark caveat:** README performance/scale claims are project statements; no latency, recall or throughput benchmark was reproduced.
- Not verified: vector recall, index correctness, GPU compatibility, distributed failover, storage durability, query latency or production operations.
