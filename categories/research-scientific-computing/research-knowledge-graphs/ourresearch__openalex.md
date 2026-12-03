---
repository: ourresearch/openalex
url: https://github.com/ourresearch/openalex
category: research-scientific-computing
subcategory: research-knowledge-graphs
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_readme_only
audit_date: 2026-12-04
verification_scope: README and root file inventory inspected; repository is an index of related OpenAlex repositories, with no application source/build manifest or LICENSE
---

# ourresearch/openalex

**GitHub:** [https://github.com/ourresearch/openalex](https://github.com/ourresearch/openalex)  
**Category:** Research and scientific computing / OpenAlex scholarly knowledge graph ecosystem  
**Default branch:** `main`  
**Audit status:** README/catalogue-only review. The inspected repository README lists the open-source codebases used to build, deploy and document OpenAlex; it does not contain the OpenAlex database/API implementation itself.

## Technology stack

- **Project type:** README index of repositories making up the OpenAlex software ecosystem.
- **Linked components:** The README lists OpenAlex Guts, Elasticsearch API, documentation, website, API tutorials, n-grams API and Elasticsearch backend/configuration repositories.
- **Data product:** OpenAlex is described as an open scholarly catalogue connecting papers, authors, institutions and journals; the linked component repositories support its computation, APIs and documentation.
- **Runtime/build:** No root application source, package/dependency manifest or build system was present in the inspected root listing.
- **License:** No root LICENSE was found in the inspected root listing; license terms for the linked repositories must be checked individually.

## Core features

- Provides a directory of the open-source repositories used to build, deploy and document OpenAlex.
- Points to data-computation code, API implementations, docs, website, API tutorials, n-gram service and Elasticsearch infrastructure.
- Helps developers identify the relevant subproject rather than treating the entire OpenAlex service as one repository.
- Acts as an ecosystem map, not a local scholarly graph database or standalone API server.

## Why and how it is useful

This repository is useful as a starting point for researchers and engineers who want to understand the OpenAlex code ecosystem or locate a specific implementation, tutorial or documentation project. For actual scholarly metadata, use the OpenAlex API/data service; for source-level investigation, follow the specific linked repository.

## Evidence and verification status

- [Upstream README](https://github.com/ourresearch/openalex/blob/main/README.md)
- [OpenAlex website](https://openalex.org/)
- [OpenAlex API documentation](https://docs.openalex.org/)
- Verified: repository index purpose and the linked source subprojects listed in its README.
- **Scope caveat:** This repository is an index, not the source code for every OpenAlex service. Its README links to separate repos that have independent manifests, licenses and maintenance.
- **License caveat:** No root license was found in the inspected root listing. Do not assume all linked projects share a single license.
- Not verified: completeness of the repository list, active status of each linked repo, API availability, data freshness or any subproject's source/license terms.
