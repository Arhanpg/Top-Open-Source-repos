# aws-ia/terraform-aws-bedrock

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-bedrock
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:35:30+00:00

## Project purpose

Amazon Bedrock is a fully managed service that offers a choice of foundation models (FMs) along with a broad set of capabilities for building generative AI applications.

## Why this project is used

Amazon Bedrock module for generative AI applications available on the Terraform registry.

## Core features

- **Embedding Model Configuration**: Fine-tune your embedding model settings with:: **Embedding Model Configuration**: Fine-tune your embedding model settings with:
  - Evidence: README.md#Advanced Vector Knowledge Base Features
- embedding_model_dimensions: Specify vector dimensions explicitly: embedding_model_dimensions: Specify vector dimensions explicitly
  - Evidence: README.md#Advanced Vector Knowledge Base Features
- embedding_data_type: Define the data type for vectors: embedding_data_type: Define the data type for vectors
  - Evidence: README.md#Advanced Vector Knowledge Base Features
- **Supplemental Data Storage**: Store additional data alongside vector embeddings:: **Supplemental Data Storage**: Store additional data alongside vector embeddings:
  - Evidence: README.md#Advanced Vector Knowledge Base Features
- create_supplemental_data_storage = true: create_supplemental_data_storage = true
  - Evidence: README.md#Advanced Vector Knowledge Base Features
- supplemental_data_s3_uri: S3 URI for supplemental data storage: supplemental_data_s3_uri: S3 URI for supplemental data storage
  - Evidence: README.md#Advanced Vector Knowledge Base Features

## Technology stack

- Languages: HCL, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-bedrock/blob/main/README.md
- README SHA: 88f5f4062933198c585e9b08e643bb4498e3432a
- Manifests: .project_automation/functional_tests/Dockerfile, .project_automation/publication/Dockerfile, .project_automation/static_tests/Dockerfile
- Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh
- Git tree state: captured
- Evidence fingerprint: 437856b1b3f8a706f740306d6467c22a21c2803873405ece2857d414919b2416

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
