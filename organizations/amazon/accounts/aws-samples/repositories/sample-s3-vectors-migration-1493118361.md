# aws-samples/sample-s3-vectors-migration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-s3-vectors-migration](https://github.com/aws-samples/sample-s3-vectors-migration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-s3-vectors-migration/blob/main/README.md)
- README blob SHA: 5982f6b448a277502f5e0c520e7c181df0381a87
- README bytes captured: 33730
- README truncated at capture limit: False
- Repository ID: 1493118361
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Migrate embeddings from Pinecone or pgvector to Amazon S3 Vectors, with a hot index, pointer-based retrievers and a nightly re-embed.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T06:10:26+00:00

### Short excerpt (up to 300 words)

> Python 3.11 to 3.13 See CONTRIBUTING for more

### README headings

- Migrate vectors from Pinecone or pgvector to Amazon S3 Vectors
- Prerequisites
- Run order
- 0. Create the vector bucket (needs s3vectors:CreateVectorBucket)
- 1. Export (pick one)
- 2. Check it offline: dimension, metadata sizes, batch plan.
- Add --index-mode ENHANCED if the index will be ENHANCED (see below).
- 3. Create the index and load
- 4. Point the app at it
- 5. Query through the retriever
- 6. Schedule the re-embed (cron, EventBridge Scheduler, or a container task)
- 7. Delete the local export once the load is verified
- Metadata: decide non-filterable keys before you create the index
- Filtering and distance metrics
- Optional: a smaller second index
- Switching the retriever
- LangChain
- LlamaIndex
- Pointer TTL and the flip
- Nightly re-embed and the pointer swap
- Rollback
- IAM
- SSE-KMS buckets and indexes
- Cleanup
- Tests
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> Python 3.11 to 3.13

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 206,999 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: boto3, botocore, langchain-aws, langchain-core, llama-index-core, llama-index-embeddings-bedrock, llama-index-vector-stores-s3, numpy, pgvector, pinecone, psycopg

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-11T19:58:38Z
- Last pushed: 2026-12-11T19:53:15Z
- Topics: amazon-bedrock, amazon-s3, aws, embeddings, langchain, llamaindex, pgvector, pinecone, s3-vectors, sample, vector-database

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-s3-vectors-migration)
- [README](https://github.com/aws-samples/sample-s3-vectors-migration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-s3-vectors-migration/issues)
- [Releases](https://github.com/aws-samples/sample-s3-vectors-migration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
