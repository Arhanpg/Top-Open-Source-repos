---
repository: julianschelb/zotero-citation-graph
url: https://github.com/julianschelb/zotero-citation-graph
category: research-scientific-computing
subcategory: citation-tools
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, package.json, manifest.json, MIT LICENSE and bundled D3 license notice inspected
---

# julianschelb/zotero-citation-graph

**GitHub:** [https://github.com/julianschelb/zotero-citation-graph](https://github.com/julianschelb/zotero-citation-graph)  
**Category:** Research and scientific computing / Zotero citation graph plugin  
**Default branch:** `main`  
**Audit status:** Manual static review of the Zotero plugin manifest, JavaScript build scripts, citation-source integrations and license notices. No Zotero installation or citation-fetch self-test was run in this audit.

## Technology stack

- **Runtime:** JavaScript ES modules; package `zotero-citation-graph`, version 0.1.0.
- **Host integration:** Zotero plugin manifest with declared compatibility from Zotero 7 through Zotero 10.
- **UI/visualization:** Plugin UI and content views, with bundled D3.js for visualization.
- **Citation sources:** OpenAlex and Semantic Scholar; the README also describes optional use of Zotero's own Related links.
- **Build/test tooling:** Node.js scripts for plugin packaging, syntax checks, ESLint and a throwaway-profile end-to-end self-test.
- **License:** MIT for the project; bundled D3.js has a separate ISC license notice.

## Core features

- Builds citation graphs for a Zotero collection, subcollection, selected items or an entire library.
- Shows the graph as a force-directed network or a year-based timeline.
- Displays citation relationships in the item pane, including what a paper builds on and what builds on it.
- Fetches reference lists from OpenAlex and Semantic Scholar and matches them to items in the user's library.
- Supports search, group toggles, zoom/pan/drag, citation status tags, progress display and cached citation data.
- Offers settings for API keys, polite-pool email, status tags and use of Zotero Related links.

## Why and how it is useful

Zotero Citation Graph is useful for researchers who manage references in Zotero and want to explore citation relationships without exporting the library into a separate graph application. It provides a collection-level view for literature discovery and a per-paper view for tracing intellectual lineage.

## Evidence and verification status

- [Upstream README](https://github.com/julianschelb/zotero-citation-graph/blob/main/README.md)
- [Package manifest](https://github.com/julianschelb/zotero-citation-graph/blob/main/package.json)
- [Zotero plugin manifest](https://github.com/julianschelb/zotero-citation-graph/blob/main/manifest.json)
- [LICENSE](https://github.com/julianschelb/zotero-citation-graph/blob/main/LICENSE)
- [D3 license notice](https://github.com/julianschelb/zotero-citation-graph/blob/main/content/lib/LICENSE-d3.txt)
- Verified: package and plugin versions, Zotero compatibility declaration, build/check/test scripts, citation source integrations and MIT/ISC license notices.
- **Maturity caveat:** README labels 0.1.0 as the first version. It reports an end-to-end self-test against Zotero 10.0.1 and declares compatibility from Zotero 7; these are upstream statements, not tests reproduced here.
- **Privacy caveat:** README says only title/DOI lookups leave the local Zotero library and that library contents are not modified. Verify network behavior and provider privacy terms before using the plugin with confidential bibliographies.
- **Data caveat:** Citation coverage relies on external reference lists and identity matching. Missing edges can mean a reference was not found or resolved, not necessarily that no citation exists.
- Not verified: plugin installation, Zotero compatibility, citation matching quality, API quotas, graph rendering or the self-test.
