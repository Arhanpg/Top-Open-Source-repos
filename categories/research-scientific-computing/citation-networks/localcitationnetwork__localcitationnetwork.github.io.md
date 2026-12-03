---
repository: localcitationnetwork/localcitationnetwork.github.io
url: https://github.com/localcitationnetwork/localcitationnetwork.github.io
category: research-scientific-computing
subcategory: citation-networks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, index.html, index.js, GPL-3 LICENSE and bundled frontend library references inspected
---

# localcitationnetwork/localcitationnetwork.github.io

**GitHub:** [https://github.com/localcitationnetwork/localcitationnetwork.github.io](https://github.com/localcitationnetwork/localcitationnetwork.github.io)  
**Category:** Research and scientific computing / citation-network visualization  
**Default branch:** `master`  
**Audit status:** Manual static review of the browser application, citation API integrations and GPL-3 license. No website workflow, citation retrieval, or graph rendering was executed.

## Technology stack

- **Application type:** Client-side browser application built with HTML and JavaScript.
- **UI libraries:** Vue.js and Buefy; `index.html` loads bundled Vue, Buefy and vis-network assets from `lib/`.
- **Visualization:** vis-network for interactive graph/network rendering.
- **Data sources:** OpenAlex, Semantic Scholar, Crossref and OpenCitations are documented as sources of scholarly metadata and citation relationships.
- **Persistence:** Browser local storage and downloadable/importable files are used by the frontend workflow.
- **License:** GNU General Public License v3.0 (GPL-3.0).

## Core features

- Visualizes local citation networks derived from a user-selected set of seed papers.
- Retrieves cited/citing relationships and recommends additional papers as “Top Cited” and “Top Citing”.
- Supports “All Cited” and “All Citing” views for citation searching and literature-review workflows.
- Reads citation data from OpenAlex, Semantic Scholar, Crossref and OpenCitations.
- Provides an interactive browser-based graph for exploring paper relationships.
- README says the project is open source under GPL-3 and invites contributors; the maintainer notes limited time for further development.

## Why and how it is useful

Local Citation Network is useful for literature reviews where a researcher wants to expand a seed set of papers by following incoming and outgoing citation links. It provides a visual alternative to repeatedly searching bibliographic databases, especially when identifying nearby papers that may be relevant to a systematic or scoping review.

## Evidence and verification status

- [Upstream README](https://github.com/localcitationnetwork/localcitationnetwork.github.io/blob/master/README.md)
- [Application entry point](https://github.com/localcitationnetwork/localcitationnetwork.github.io/blob/master/index.html)
- [Citation/network logic](https://github.com/localcitationnetwork/localcitationnetwork.github.io/blob/master/index.js)
- [GPL-3 LICENSE](https://github.com/localcitationnetwork/localcitationnetwork.github.io/blob/master/LICENSE)
- Verified: browser application structure, bundled UI/graph libraries, documented scholarly APIs and GPL-3 license.
- **API caveat:** External bibliographic APIs can change, rate-limit requests or return incomplete citation coverage. The application’s graph should not be treated as a complete representation of all citations.
- **Maintenance caveat:** The README says the maintainer has limited time for the project and is seeking contributors. Confirm current API behavior and maintenance before adopting it as a critical research workflow.
- **License caveat:** GPL-3.0 copyleft obligations apply to distribution of covered derivative works; check bundled frontend library notices separately.
- Not verified: current API compatibility, citation completeness, graph correctness, retraction detection, browser compatibility or production availability.
