---
repository: kushaldave002/citation-lens
url: https://github.com/kushaldave002/citation-lens
category: research-scientific-computing
subcategory: citation-tools
source_report: Batch 1 discovery queue
audit_status: preliminary_readme_review
---
# kushaldave002/citation-lens

**Repository:** [kushaldave002/citation-lens](https://github.com/kushaldave002/citation-lens)  
**Category:** research-scientific-computing / citation-tools  
**Dossier status:** Preliminary README review only.

## What it does
Pin a paper to the board and follow the red string: what it builds on, and what builds on it. Citation Lens turns a single Semantic Scholar lookup into a small citation family tree — search a title, get the paper's most influential references and citations pinned around it, then click any of them to walk the graph one hop at a time. The same lookup is also exposed as an [MCP](https://modelcontextprotocol.io) tool, so an agent can pull a paper's lineage the same way a person clicks through it. Semantic Scholar's unauthenticated API is a single pool shared by everyone hitting it without a key, and it throttles hard and unpredictably (a real `429` came back mid-build of this project). A multi-hop crawl fans out fast and dies under that pool, so Citation Lens keeps every lookup to a **fixed, small cost regardless of how popular the paper is**: one call for the paper itself, one for its top r

## Core features
- **Citation Lens** — README section; details require deeper verification.
- **Why it's not a naive citation-graph crawler** — README section; details require deeper verification.
- **Using it** — README section; details require deeper verification.
- **Using it as an MCP tool** — README section; details require deeper verification.
- **List tools** — README section; details require deeper verification.
- **Search papers** — README section; details require deeper verification.
- **Get a paper's citation lineage** — README section; details require deeper verification.
- **Configuration** — README section; details require deeper verification.
- **Run locally** — README section; details require deeper verification.
- **Deploy** — README section; details require deeper verification.

## Technology stack
- Technologies/frameworks mentioned by README: C, Semantic Scholar, MCP.
- README keyword matches only; inspect manifests and source before treating as a complete stack.

## Why / how it is useful
Potentially useful for robotics simulation/learning, research discovery, citation graph construction or scientific-paper workflows as indicated by the README. Verify data provenance, reproducibility, hardware and maintenance before use.

## Evidence
- [Upstream README](https://github.com/kushaldave002/citation-lens/blob/HEAD/README.md)
- README length: 2552 characters
- Headings sampled: Citation Lens; Why it's not a naive citation-graph crawler; Using it; Using it as an MCP tool; List tools; Search papers; Get a paper's citation lineage; Configuration; Run locally; Deploy

## Verification limits
No robot hardware, simulation, model-training, scholarly dataset, API calls, benchmark, build or runtime tests were independently performed in this preliminary record.
