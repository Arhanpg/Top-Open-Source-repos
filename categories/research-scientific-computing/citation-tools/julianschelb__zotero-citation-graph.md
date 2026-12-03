---
repository: julianschelb/zotero-citation-graph
url: https://github.com/julianschelb/zotero-citation-graph
category: research-scientific-computing
subcategory: citation-tools
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, package.json, manifest.json, build script, MIT LICENSE and D3 license notice inspected
---

# julianschelb/zotero-citation-graph

**GitHub:** [https://github.com/julianschelb/zotero-citation-graph](https://github.com/julianschelb/zotero-citation-graph)  
**Category:** Research and scientific computing / Zotero citation graph plugin  
**Default branch:** `main`  
**Audit status:** Manual static review of the Zotero plugin, packaging/build scripts and licenses. The README reports an end-to-end self-test against Zotero 10.0.1, but that test was not rerun during this audit.

## Technology stack

- **Plugin platform:** Zotero plugin using its manifest/update system (manifest version 2); README declares compatibility from Zotero 7 and manifest allows Zotero 7–10.
- **Language/runtime:** JavaScript ES modules; Node.js used for linting, syntax checks and packaging.
- **Visualization:** D3.js bundled for graph/timeline views.
- **Citation sources:** OpenAlex and Semantic Scholar; Zotero's own Related links can optionally be drawn.
- **Build:** Node scripts plus the system `zip` CLI create an installable `.xpi` and update metadata.
- **License:** MIT for the plugin; bundled D3.js has a separate ISC license notice.

## Core features

- Draws citation networks for a Zotero collection, subcollection, selected papers or an entire library.
- Provides force-directed and timeline graph layouts, plus an item-pane “Citations” section.
- Resolves papers in OpenAlex and Semantic Scholar, then matches references against other items in the user's Zotero library.
- Shows paper metadata, abstracts, authors, venue, notes, DOI and “Builds on” / “Built on by” relationships.
- Caches fetched results under the Zotero data directory to avoid refetching unchanged items.
- Supports status tags for a user's research workflow and optional Zotero Related-link edges.

## Why and how it is useful

Zotero Citation Graph is useful for researchers who already manage literature in Zotero and want to see relationships within their own library. The graph can highlight papers that connect items in a collection, while the timeline view helps inspect the direction and chronology of research influence. It is a Zotero extension, not a standalone scholarly citation database.

## Evidence and verification status

- [Upstream README](https://github.com/julianschelb/zotero-citation-graph/blob/main/README.md)
- [package.json](https://github.com/julianschelb/zotero-citation-graph/blob/main/package.json)
- [Zotero manifest](https://github.com/julianschelb/zotero-citation-graph/blob/main/manifest.json)
- [Build script](https://github.com/julianschelb/zotero-citation-graph/blob/main/scripts/build.mjs)
- [MIT LICENSE](https://github.com/julianschelb/zotero-citation-graph/blob/main/LICENSE)
- [Bundled D3 license notice](https://github.com/julianschelb/zotero-citation-graph/blob/main/content/lib/LICENSE-d3.txt)
- Verified: plugin version 0.1.0, supported Zotero versions, Node-based packaging/check scripts, API data sources and MIT/ISC license notices.
- **Citation coverage caveat:** The README explains that missing edges can reflect a missing/unresolved reference list, not an absence of a citation. Do not use an incomplete graph as proof that two papers are unrelated.
- **External-data caveat:** Paper title/DOI lookups are sent to OpenAlex and optionally Semantic Scholar. Semantic Scholar rate limits can affect retrieval speed; an API key may be needed for larger collections.
- **Privacy caveat:** The README says the plugin does not modify the Zotero library and caches citation data locally. This audit did not inspect all data flows or independently test network requests.
- Not verified: plugin install, build output, Zotero 7–10 compatibility, citation resolution coverage, graph correctness or API reliability.
