# NVIDIA/GenerativeAIExamples

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/GenerativeAIExamples
- Default branch inspected: main
- Repository ID: 707237272
- Licence: Apache-2.0 at the repository source level, subject to individual third-party/sample notices.
- Audit status: manual_reviewed
- Confidence: high for the selected RAG example and its container recipe; repository contains many independent examples.
- Manual review date: 2026-12-18

## Project purpose

A catalogue of reference workflows for integrating NVIDIA accelerated compute and AI microservices into generative-AI systems, including RAG, agentic workflows, data flywheels, model fine-tuning and evaluation.

## Core features

- RAG pipelines and document ingestion examples.
- Agentic workflows, tool calling, knowledge-graph retrieval and data-flywheel demonstrations.
- Integration examples for NeMo microservices, NVIDIA NIMs, Guardrails, LangChain and RAPIDS.
- Multiple independent subprojects with their own dependency manifests and service/container recipes.

## Technology and architecture

- Mixed Python, notebooks, JavaScript/TypeScript, Docker and frontend examples.
- The inspected RAG chain-server requirements include FastAPI/Uvicorn, LangChain/LlamaIndex, Milvus/PostgreSQL vector stores, pgvector, MinIO, OpenTelemetry and embedding/document parsing libraries.
- A sampled RAG Dockerfile uses an Ubuntu 22.04 base, installs Python 3.10 and pip, downloads NLTK data and a Hugging Face embedding model at image-build time, and sets the sample data directory permissions to 777.
- The project security policy routes vulnerabilities to NVIDIA PSIRT rather than public GitHub issues.

## Security and maintenance caveats

- The reviewed RAG Dockerfile is an example subproject, not a universal repo-wide container template. Its curl-to-pip bootstrap pattern, build-time network downloads and world-writable temporary data directory should be revisited before using it as a production baseline.
- Pin and verify base images, bootstrap tooling, model artefacts and package hashes in production builds. Apply least-privilege ownership/modes to data directories and remove build-only tools from runtime images.
- Vector stores, uploaded documents, extracted text and model outputs must be treated as untrusted data; enforce file limits, parser timeouts, tenant isolation and retrieval access checks in the consuming application.
- No confirmed vulnerability was established by the selected static review.

## Evidence

- [README](https://github.com/NVIDIA/GenerativeAIExamples/blob/main/README.md)
- [SECURITY.md](https://github.com/NVIDIA/GenerativeAIExamples/blob/main/SECURITY.md)
- [RAG chain-server requirements](https://github.com/NVIDIA/GenerativeAIExamples/blob/main/RAG/src/chain_server/requirements.txt)
- [RAG chain-server Dockerfile](https://github.com/NVIDIA/GenerativeAIExamples/blob/main/RAG/src/chain_server/Dockerfile)

## Review boundary

Manual static review of repository README, security policy, one RAG dependency file and its Dockerfile. No container build, dependency audit, model download, RAG request, vector database deployment, document ingestion, integration test or benchmark was performed.
