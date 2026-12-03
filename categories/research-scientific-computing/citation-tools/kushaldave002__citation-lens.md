---
repository: kushaldave002/citation-lens
url: https://github.com/kushaldave002/citation-lens
category: research-scientific-computing
subcategory: citation-tools
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_source_verified
audit_date: 2026-12-04
verification_scope: README, package.json, Vercel API handlers and Semantic Scholar client source inspected; no root LICENSE found
---

# kushaldave002/citation-lens

**GitHub:** [https://github.com/kushaldave002/citation-lens](https://github.com/kushaldave002/citation-lens)  
**Category:** Research and scientific computing / citation lineage web app and MCP service  
**Default branch:** `master`  
**Audit status:** Source-backed static review of the web app, Semantic Scholar API client, MCP endpoint and Node metadata. No Vercel deployment or live API request was executed.

## Technology stack

- **Runtime:** Node.js 18+; package `citation-lens` version 2.0.0 in the inspected manifest.
- **Application:** JavaScript ES modules deployed using Vercel serverless API handlers.
- **External data:** Semantic Scholar Graph API.
- **Agent interface:** JSON-RPC 2.0 endpoint at `/api/mcp` exposing paper-search and citation-lineage tools.
- **Caching/rate management:** In-memory warm-instance cache with a 10-minute TTL, bounded request timeout and typed rate-limit errors.
- **License:** No root LICENSE file was present in the inspected repository listing; reuse permissions are not established by the files reviewed.

## Core features

- Searches scholarly papers by title using Semantic Scholar.
- Builds a bounded citation family around a selected paper: the paper itself, selected references (“builds on”) and citing papers (“cited by”).
- Ranks returned edges using Semantic Scholar's influential-citation indicator and citation counts.
- Uses fixed-size result limits and parallel API requests rather than recursively crawling an unbounded citation graph.
- Exposes the same search and lineage functions as MCP tools so an AI agent can request citation context.
- Provides a lightweight browser UI for exploring the citation family one hop at a time.

## Why and how it is useful

Citation Lens is useful for quick, bounded exploration of a paper's citation neighborhood, either manually in a browser or through an MCP-enabled research assistant. Its deliberate limit on graph depth reduces pressure on the shared unauthenticated Semantic Scholar API and gives the researcher control over each additional hop.

## Evidence and verification status

- [Upstream README](https://github.com/kushaldave002/citation-lens/blob/master/README.md)
- [package.json](https://github.com/kushaldave002/citation-lens/blob/master/package.json)
- [MCP JSON-RPC handler](https://github.com/kushaldave002/citation-lens/blob/master/api/mcp.js)
- [Semantic Scholar client](https://github.com/kushaldave002/citation-lens/blob/master/api/_s2.js)
- [Vercel configuration](https://github.com/kushaldave002/citation-lens/blob/master/vercel.json)
- Verified: Node engine floor, package version, MCP tool definitions, Semantic Scholar endpoint, cache/timeout/rate-limit handling and bounded citation lookups.
- **License caveat:** The package manifest does not declare a license and no repository LICENSE was found in the inspected root listing. Do not assume the code is open-source or freely reusable based solely on public visibility.
- **API caveat:** Citation Lens depends on Semantic Scholar availability, rate limits and metadata quality. Its README notes that the unauthenticated shared API pool may return HTTP 429; an optional API key raises rate limits.
- **Deployment caveat:** The cache is in-memory and tied to a warm serverless instance. It is not durable or shared across instances, so repeated requests across serverless cold starts may call the API again.
- Not verified: endpoint deployment, JSON-RPC interoperability, API limits, citation ranking quality, cache hit rate or production reliability.
