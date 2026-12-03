---
repository: localcitationnetwork/localcitationnetwork.github.io
url: https://github.com/localcitationnetwork/localcitationnetwork.github.io
category: research-scientific-computing
subcategory: citation-networks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, LICENSE and index.html/static application dependencies inspected
---

# localcitationnetwork/localcitationnetwork.github.io

**GitHub:** [https://github.com/localcitationnetwork/localcitationnetwork.github.io](https://github.com/localcitationnetwork/localcitationnetwork.github.io)  
**Category:** Research and scientific computing / interactive citation-network visualization  
**Default branch:** `master`  
**Audit status:** Manual static review of the published web application, citation-data sources and GPL license. No citation dataset was fetched and no graph was generated.

## Technology stack

- **Project type:** Static JavaScript web application hosted through GitHub Pages.
- **Frontend libraries:** Vue.js, Buefy and vis-network are loaded from the repository's `lib/` assets.
- **Application code:** Browser-side JavaScript in `index.js` and supporting scripts such as `bookmarklet.js`.
- **Data integrations:** README describes OpenAlex, Semantic Scholar, Crossref and Zotero Cita; the current `index.html` metadata also names OpenCitations among the reference sources.
- **License:** GNU General Public License v3.0 (GPL-3.0).

## Core features

- Visualizes a local citation network around a user-provided set of seed papers.
- Represents papers as graph nodes and citation relationships as directed edges.
- Suggests missing papers using “Top Cited” and “Top Citing” views.
- Provides “All Cited” and “All Citing” views for citation discovery and literature-review workflows.
- Uses citation relationships to help researchers expand a seed-paper collection and identify relevant work.
- Provides a browser-based interface and example data; it is not a general-purpose citation-index database.

## Why and how it is useful

Local Citation Network is useful for literature reviews where a researcher already has a small collection of seed papers and wants to discover nearby work through citations. It can expose related papers that keyword searches may miss and help visualize how the local set connects to the wider scholarly literature.

## Evidence and verification status

- [Upstream README](https://github.com/localcitationnetwork/localcitationnetwork.github.io/blob/master/README.md)
- [LICENSE](https://github.com/localcitationnetwork/localcitationnetwork.github.io/blob/master/LICENSE)
- [Application HTML](https://github.com/localcitationnetwork/localcitationnetwork.github.io/blob/master/index.html)
- [Application JavaScript](https://github.com/localcitationnetwork/localcitationnetwork.github.io/blob/master/index.js)
- Verified: static web-app structure, Vue/Buefy/vis-network references, citation-network workflow and GPL-3.0 license.
- **Maintenance caveat:** The README says the maintainer has limited time and is actively looking for contributors. Check current issue/commit activity before depending on it as a maintained service.
- **External-data caveat:** Citation completeness and matching depend on the external scholarly APIs and their coverage. Missing edges may reflect unresolved references or incomplete provider data rather than an absent citation.
- **Privacy caveat:** The application needs paper identifiers/titles to query external citation services. Review what metadata is sent to each provider when using sensitive or unpublished research.
- Not verified: API availability, citation coverage, matching precision, graph correctness, current browser compatibility or ongoing maintenance.
