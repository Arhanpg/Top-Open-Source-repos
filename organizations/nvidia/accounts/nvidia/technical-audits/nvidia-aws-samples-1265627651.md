# NVIDIA/nvidia-aws-samples

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvidia-aws-samples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:36:01+00:00

## Project purpose

**Table Of Contents**

## Why this project is used

NVIDIA GPU Accelerated Application Samples in Amazon Web Services (AWS)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, HCL, Python, Shell, TypeScript, Dockerfile, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/lambda-layer-kubectl-v29, @types/jest, @types/node, aws-cdk, aws-cdk-lib, bleach, boto3, botocore, constructs, dataclass-wizard, eslint, fastapi, globals, jest, jinja2, langchain, langchain-community, langchain-core, langchain-elasticsearch, langchain-milvus, langchain-nvidia-ai-endpoints, lark, minio, nv-ingest-api, nv-ingest-client, opensearch-py, pdfplumber, protobuf, pydantic, pymilvus, pymilvus-model, python-dateutil, python-multipart, pyyaml, redis, requests, requests-aws4auth, sagemaker, source-map-support, tritonclient, ts-jest, ts-node, typescript, uvicorn
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: agentic/eks/deep-research-blueprint/opensearch/main.py, agentic/eks/rag-blueprint/opensearch/main.py, inference/eks/nim/nim-eks-cdk/lib/efs-stack.ts, inference/eks/nim/nim-eks-cdk/lib/eks-cluster-stack.ts

## Setup and usage

- Quickstart: 1. Clone this repository:
- Quickstart: git clone https://github.com/NVIDIA/nvidia-aws-samples.git
- Quickstart: cd nvidia-aws-samples
- Quickstart: 2. Browse the Samples section below and pick the one that matches your use case.
- Quickstart: 3. Follow the README inside that sample's directory for setup and run instructions.
- Usage: Each sample directory contains its own README with detailed deployment and usage instructions. In general:
- Usage: 1. Provision the required AWS infrastructure (cluster, compute, networking, storage) as described in the sample.
- Usage: 2. Deploy the NVIDIA software components.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nvidia-aws-samples/blob/main/README.md
- README SHA: 2a3d59deb0740f3d624e3aaedafa8e972c8e8d7e
- Manifests: inference/sagemaker/nim/Dockerfile, inference/sagemaker/nim/requirements.txt, inference/terraform-aws-nim/shim/Dockerfile, agentic/eks/deep-research-blueprint/opensearch/pyproject.toml, agentic/eks/rag-blueprint/opensearch/pyproject.toml, inference/eks/nim/nim-eks-cdk/package.json
- Sampled source files: agentic/eks/deep-research-blueprint/opensearch/main.py, agentic/eks/rag-blueprint/opensearch/main.py, inference/eks/nim/nim-eks-cdk/lib/efs-stack.ts, inference/eks/nim/nim-eks-cdk/lib/eks-cluster-stack.ts
- Git tree state: captured
- Evidence fingerprint: 16949fabf0abcd66c949035065ad80c1b48ccdb44ed602fe4dfde6fa3435d1a3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
