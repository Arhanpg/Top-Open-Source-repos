---
repository: paperless-ngx/paperless-ngx
url: https://github.com/paperless-ngx/paperless-ngx
category: desktop-self-hosted
subcategory: document-management
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, GPL-3.0 LICENSE and deployment guidance inspected
---

# paperless-ngx/paperless-ngx

**GitHub:** [https://github.com/paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)  
**Category:** Desktop and self-hosted software / document management and searchable archives  
**Default branch:** `dev`  
**Audit status:** Manual static review of the document-management application, Python dependency manifest, container deployment model and license. No Paperless-ngx instance or OCR pipeline was deployed.

## Technology stack

- **Language/runtime:** Python 3.11+; package version 3.5.1 in the inspected `pyproject.toml`.
- **Web framework:** Django 5.2, Django REST Framework and related authentication/permissions packages.
- **Background processing:** Celery, Redis and Django Channels.
- **Document processing:** OCRmyPDF, PDF/image conversion and indexing libraries, Tika client, Tantivy and language detection.
- **AI/search integrations:** LlamaIndex, Hugging Face/Ollama/OpenAI-compatible integration packages and embedding/model connectors are present in the dependency manifest.
- **Deployment:** Docker Compose is documented as the easiest setup, with alternative installation methods in the official docs.
- **License:** GNU General Public License v3.0 (GPL-3.0).

## Core features

- Self-hosted document management system that turns scanned and uploaded documents into a searchable archive.
- Imports, processes, indexes and stores physical/electronic documents.
- Provides document metadata, tagging, search, correspondents, document types and workflow management.
- Supports OCR and document-processing pipelines, with searchable text and archive access.
- Offers Docker Compose deployments and migration guidance from Paperless-ng.
- Includes API and integration surfaces for external tools, including MCP connectors.

## Why and how it is useful

Paperless-ngx is useful for households and organizations that want to digitize paper documents, centralize records and search across an archive they operate themselves. It provides the actual document ingestion and management platform; other connectors such as Paperless-MCP are optional integration layers.

## Evidence and verification status

- [Upstream README](https://github.com/paperless-ngx/paperless-ngx/blob/dev/README.md)
- [Python package metadata](https://github.com/paperless-ngx/paperless-ngx/blob/dev/pyproject.toml)
- [GPL-3.0 LICENSE](https://github.com/paperless-ngx/paperless-ngx/blob/dev/LICENSE)
- [Installation documentation](https://docs.paperless-ngx.com/setup/)
- Verified: package version, Python minimum, Django/worker/OCR/search/AI dependency families, Docker Compose positioning and GPL-3.0 license.
- **License caveat:** GPL-3.0 applies to the project code; review the licenses of bundled/optional third-party tools, model weights and external services separately.
- **Privacy/security caveat:** Document archives can contain highly sensitive personal, financial or identity information. Restrict network access, configure authentication and backups, protect storage volumes and verify that external OCR/LLM integrations do not send confidential documents to providers unexpectedly.
- **Version caveat:** The inspected branch is `dev` and declares version 3.5.1; use the appropriate stable release and its matching deployment guide for production.
- Not verified: OCR accuracy, document retention behavior, search relevance, backup/restore, upgrade safety or production security.
