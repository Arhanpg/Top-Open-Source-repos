---
repository: docling-project/docling-graph
url: https://github.com/docling-project/docling-graph
category: rag-knowledge-systems
subcategory: document-graphs
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, pyproject.toml and MIT LICENSE inspected
---

# docling-project/docling-graph

**GitHub:** [https://github.com/docling-project/docling-graph](https://github.com/docling-project/docling-graph)  
**Category:** RAG and knowledge systems / document-to-knowledge-graph extraction  
**Default branch:** `main`  
**Audit status:** Manual static review of the Python package, dependency manifest, extraction paths and license. No document corpus, LLM provider or graph extraction benchmark was run.

## Technology stack

- **Language/runtime:** Python 3.10 to below 4.0; the inspected package manifest lists Python 3.10–3.13 classifiers.
- **Package:** `docling_graph`, version 1.10.0 in `pyproject.toml`; setuptools build.
- **Document processing:** Docling/Docling Core, with `docling-slim` as the core dependency and additional document-format extras.
- **Data/graph model:** Pydantic v2 and NetworkX 3+ for validated structured objects and directed graphs.
- **Model routing:** LiteLLM-based LLM extraction and a local VLM path through Docling; README also indicates vLLM and Ollama compatibility.
- **CLI/output:** Typer and Rich; command entry point `docling-graph`.
- **License:** MIT.

## Core features

- Converts supported documents into validated Pydantic objects and then constructs a directed knowledge graph.
- Represents semantic relationships between domain entities, rather than relying only on approximate text-embedding similarity.
- README highlights structured entity/relationship extraction use cases in chemistry, finance and legal documents.
- Offers two extraction paths: local visual-language-model extraction through Docling and LLM-based extraction routed through LiteLLM.
- Provides configurable graph construction and CLI workflows for document-to-graph processing.
- Can serve as a structured knowledge layer for downstream graph queries and RAG workflows.

## Why and how it is useful

Docling Graph is useful when a RAG or analytics system needs explicit entity relationships extracted from documents—for example, connecting chemical compounds and reactions, financial instruments and dependencies, or legal concepts and clauses. It provides a graph representation that can complement vector retrieval, especially when answers depend on relationships between entities.

## Evidence and verification status

- [Upstream README](https://github.com/docling-project/docling-graph/blob/main/README.md)
- [Python package metadata](https://github.com/docling-project/docling-graph/blob/main/pyproject.toml)
- [LICENSE](https://github.com/docling-project/docling-graph/blob/main/LICENSE)
- Verified: package/version, Python support, Docling/Pydantic/NetworkX/LiteLLM dependency declarations, CLI entry point and MIT license.
- **Extraction-quality caveat:** README describes high-precision domain use cases, but extraction quality depends on source document quality, schema design, model selection, prompts and validation. No precision/recall results were reproduced in this audit.
- **Model/runtime caveat:** The package supports different local or remote extraction paths; the complete local conversion stack may require optional dependencies and model weights beyond the base package.
- **Data-quality caveat:** A syntactically valid Pydantic object or graph does not prove that an extracted relationship is factually correct. Retain source spans/provenance and review high-impact extracted facts.
- Not verified: graph extraction accuracy, supported language coverage, local model compatibility, graph completeness, performance or production readiness.
