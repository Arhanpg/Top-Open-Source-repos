---
repository: sunishbharat/docling-pgvector
url: https://github.com/sunishbharat/docling-pgvector
category: rag-knowledge-systems
subcategory: document-processing
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, pyproject.toml and MIT LICENSE inspected
---

# sunishbharat/docling-pgvector

**GitHub:** [https://github.com/sunishbharat/docling-pgvector](https://github.com/sunishbharat/docling-pgvector)  
**Category:** RAG and knowledge systems / PDF-to-PostgreSQL vector search pipeline  
**Default branch:** `main`  
**Audit status:** Manual static review of the PDF ingestion workflow, Python dependencies, embedding configuration, PostgreSQL/pgvector integration and license. No PDF, embedding model, database or retrieval query was run.

## Technology stack

- **Language/runtime:** Python 3.12+.
- **Package metadata:** The inspected `pyproject.toml` identifies the package as `docling-new`, version 0.1.0; repository/README name is `docling-pgvector`.
- **Document processing:** Docling for PDF conversion and HybridChunker/TableItem for semantic text chunks and Markdown table handling.
- **Embeddings:** SentenceTransformers; README's default is `BAAI/bge-base-en-v1.5` with 768-dimensional vectors.
- **Vector storage/search:** PostgreSQL with the pgvector extension and Psycopg 2.
- **Supporting libraries:** LangChain, Pydantic, PyMuPDF, PyTorch, OpenCV headless and Tenacity.
- **License:** MIT.

## Core features

- Provides a simple document-to-RAG pipeline in which a PDF is parsed by Docling, split into chunks and embedded.
- Preserves Markdown table chunks through the Docling HybridChunker/TableItem path described by the README.
- Stores the vectors in PostgreSQL/pgvector and retrieves similarity-ranked text chunks using L2 distance.
- Allows a different Hugging Face SentenceTransformer model to be selected through the embedding configuration.
- Uses a GPU when detected by the Docling conversion path, according to the README.
- README says additional CSV, web-page and other input formats are under development; PDF is the documented primary input.

## Why and how it is useful

This project is useful as a compact example of connecting document parsing, semantic chunking, embeddings and PostgreSQL vector search into one RAG ingestion path. It can help developers prototype a PDF knowledge base while retaining ordinary relational database capabilities alongside vector similarity search.

## Evidence and verification status

- [Upstream README](https://github.com/sunishbharat/docling-pgvector/blob/main/README.md)
- [Python package metadata](https://github.com/sunishbharat/docling-pgvector/blob/main/pyproject.toml)
- [LICENSE](https://github.com/sunishbharat/docling-pgvector/blob/main/LICENSE)
- Verified: Python floor, declared package/dependency set, documented PDF pipeline, chunker, default embedding model, pgvector search and MIT license.
- **Metadata caveat:** The repository README/project name is `docling-pgvector`, while the inspected manifest currently declares the package name `docling-new`. Treat the package metadata as the source for installation identity until the upstream project aligns the names.
- **Scope caveat:** README says non-PDF input formats are under development. Do not assume the project currently supports CSV/web ingestion based solely on the roadmap text.
- **Retrieval caveat:** The default model and L2 distance are example choices, not universally optimal retrieval settings. Evaluate chunk sizes, embedding model, distance metric and recall on the intended corpus.
- Not verified: installation, GPU detection, parsing quality, embedding quality, database migrations, retrieval relevance or end-to-end RAG answers.
