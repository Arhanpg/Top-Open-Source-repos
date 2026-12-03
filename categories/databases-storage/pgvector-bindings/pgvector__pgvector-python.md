---
repository: pgvector/pgvector-python
url: https://github.com/pgvector/pgvector-python
category: databases-storage
subcategory: pgvector-bindings
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, MIT LICENSE.txt and database ORM/driver integrations inspected
---

# pgvector/pgvector-python

**GitHub:** [https://github.com/pgvector/pgvector-python](https://github.com/pgvector/pgvector-python)  
**Category:** Databases and storage / Python client binding for pgvector  
**Default branch:** `master`  
**Audit status:** Manual static review of the Python package, supported adapters, examples and license. No PostgreSQL connection, vector insert or search query was executed.

## Technology stack

- **Language/runtime:** Python 3.10+.
- **Package:** PyPI package `pgvector`, version 0.5.1 in the inspected `pyproject.toml`.
- **Packaging:** Setuptools; no mandatory runtime dependencies are declared in the package manifest.
- **Database integrations:** Django, SQLAlchemy, SQLModel, Psycopg 3/2, asyncpg, pg8000 and Peewee.
- **Optional development/test dependencies:** NumPy, SciPy, pytest, asyncpg and supported database/ORM packages are listed in dependency groups.
- **License:** MIT.

## Core features

- Provides Python adapters for PostgreSQL's pgvector data types.
- Supports dense/sparse and other vector encodings through the PostgreSQL extension's types.
- Includes integrations for common Python PostgreSQL drivers and ORMs.
- Provides examples for RAG, embeddings, hybrid/sparse search, ColBERT/ColPali retrieval, image search, recommendations and bulk loading.
- Enables vector columns and query parameters to be represented as Python objects in database application code.

## Why and how it is useful

pgvector-python is useful for Python services and data/AI applications that want to store and query embeddings in PostgreSQL using familiar database libraries. It can support RAG, semantic search, hybrid retrieval and similarity-based recommendation workflows while keeping relational data and vector embeddings in one database.

## Evidence and verification status

- [Upstream README](https://github.com/pgvector/pgvector-python/blob/master/README.md)
- [Python package metadata](https://github.com/pgvector/pgvector-python/blob/master/pyproject.toml)
- [LICENSE.txt](https://github.com/pgvector/pgvector-python/blob/master/LICENSE.txt)
- [pgvector PostgreSQL extension](https://github.com/pgvector/pgvector)
- Verified: Python floor, package version, ORM/driver list, example categories and MIT license.
- **Component boundary:** This repository is a client adapter library. It does not contain the PostgreSQL server extension that implements vector storage/indexing; the target database must have pgvector installed and enabled.
- **Optional dependency caveat:** NumPy and SciPy are optional development/dependency groups rather than mandatory package dependencies. Select the extras/group required by the application.
- Not verified: ORM adapter correctness, binary serialization, index/query compatibility, accuracy of similarity results or database performance.
