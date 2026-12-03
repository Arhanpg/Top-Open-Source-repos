---
repository: docling-project/docling-core
url: https://github.com/docling-project/docling-core
category: rag-knowledge-systems
subcategory: document-processing
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, pyproject.toml and MIT LICENSE inspected
---

# docling-project/docling-core

**GitHub:** [https://github.com/docling-project/docling-core](https://github.com/docling-project/docling-core)  
**Category:** RAG and knowledge systems / document data model and transformation library  
**Default branch:** `main`  
**Audit status:** Manual static review of the Python library, data-model API, serialization/chunking features, package metadata and license. No document parser or RAG pipeline was executed.

## Technology stack

- **Language/runtime:** Python 3.10+; the inspected package classifiers include Python 3.10–3.15.
- **Package:** `docling-core`, version 2.109.0 in the inspected `pyproject.toml`.
- **Build/development:** Python package with a modern project manifest and `uv`-based development workflow.
- **Schema/modeling:** Pydantic v2, JSON Schema, JSON references and typed data models.
- **Data utilities:** pandas, Pillow, PyYAML, tabulate, DocLang, serialization and transformation helpers.
- **License:** MIT.

## Core features

- Defines the DoclingDocument Pydantic data model and APIs used by the broader Docling ecosystem.
- Provides document construction and manipulation primitives.
- Supports serialization and export to formats including Markdown and HTML.
- Includes chunking APIs intended for generative-AI and retrieval workflows.
- Provides a schema-driven foundation for representing document content and structure across downstream tools.
- Supports extension of serialization behavior for application-specific requirements.

## Why and how it is useful

Docling Core is useful for developers building document ingestion, transformation and RAG pipelines who need a consistent structured representation between parsing and downstream indexing. Its data model and chunking/serialization APIs help separate document extraction from application-specific retrieval, storage and generation logic.

## Evidence and verification status

- [Upstream README](https://github.com/docling-project/docling-core/blob/main/README.md)
- [Python package metadata](https://github.com/docling-project/docling-core/blob/main/pyproject.toml)
- [LICENSE](https://github.com/docling-project/docling-core/blob/main/LICENSE)
- Verified: package version, Python version range, Pydantic/JSON Schema dependencies, DoclingDocument role, serialization/chunking features and MIT license.
- **Component boundary:** Docling Core defines shared document types and transformations; it is not by itself the full PDF/image/document conversion engine. The higher-level Docling project and its optional conversion components provide those capabilities.
- **Version caveat:** The inspected package is version 2.109.0. Align Docling Core with the matching Docling/document-processing release to avoid schema/API mismatches.
- **Data-model caveat:** Serialization to Markdown or HTML can simplify document structures. Preserve the canonical DoclingDocument and metadata when tables, hierarchy, source locations or provenance are important.
- Not verified: parser accuracy, document conversion, chunking quality, schema stability, serialization fidelity or RAG retrieval quality.
