---
repository: ourresearch/openalex
url: https://github.com/ourresearch/openalex
category: research-scientific-computing
subcategory: research-knowledge-graphs
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_readme_only
audit_date: 2026-12-04
verification_scope: README-only repository; no source tree, build manifest or root LICENSE found in the inspected listing
---

# ourresearch/openalex

**GitHub:** [https://github.com/ourresearch/openalex](https://github.com/ourresearch/openalex)  
**Category:** Research and scientific computing / scholarly knowledge graph ecosystem  
**Default branch:** `main`  
**Audit status:** README-only review. This repository is an index of the open-source repositories used to build, deploy and document OpenAlex; it is not the complete OpenAlex software stack or scholarly dataset.

## Technology stack

- **Project type:** Repository directory/index for OpenAlex components.
- **Linked components:** `openalex-guts` (data computation), `openalex-elastic-api` (Elasticsearch-backed API), `openalex-docs`, `openalex-website`, `openalex-api-tutorials`, `openalex-ngrams-api` and `openalex-elasticsearch`.
- **Research data model:** OpenAlex is described as a scholarly catalog connecting papers, authors, institutions and journals.
- **Runtime/build:** No source code, dependency manifest or build system was present in the inspected repository.
- **License:** No root LICENSE file was found in the inspected repository listing; the component repositories can have their own licenses.

## Core features

- Lists the repositories that OurResearch uses to compute, serve and document the OpenAlex scholarly catalogue.
- Provides a map to data-processing, API, documentation, website, tutorials, n-gram and Elasticsearch components.
- Helps developers locate the relevant OpenAlex subproject rather than treating the whole service as a single code repository.
- README states that OpenAlex is an open, comprehensive catalog of scholarly works and related entities.

## Why and how it is useful

This repository is useful as a starting point for understanding OpenAlex's software decomposition and finding its component repositories. For API integration or scholarly data access, use OpenAlex's documented API/data products; for implementation work, audit the linked sub-repository that owns the relevant service.

## Evidence and verification status

- [Upstream README](https://github.com/ourresearch/openalex/blob/main/README.md)
- [OpenAlex platform](https://openalex.org/)
- Verified: repository inventory and the purpose assigned to each linked component in the README.
- **Source boundary:** The inspected root contains only README content. It does not include the OpenAlex API implementation, database, ingestion jobs or scholarly data dump.
- **License caveat:** No root license was found. The README's statement that the OpenAlex codebase is open source does not establish the license of this index repository or each linked component; check the selected sub-repository.
- Not verified: completeness of the component list, code freshness, build instructions, data update pipeline or API behavior.
