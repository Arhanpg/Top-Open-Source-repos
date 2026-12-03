---
repository: kushaldave002/citation-lens
url: https://github.com/kushaldave002/citation-lens
category: research-scientific-computing
subcategory: citation-tools
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, package.json, API route source and Vercel configuration inspected; no root LICENSE found
---

# kushaldave002/citation-lens

**GitHub:** [https://github.com/kushaldave002/citation-lens](https://github.com/kushaldave002/citation-lens)  
**Category:** Research and scientific computing / citation lineage web app and MCP tool  
**Default branch:** `master`  
**Audit status:** Manual static review of the Node/Vercel application, Semantic Scholar API routes and MCP interface. No API request or deployment was executed; no root LICENSE file was found in the inspected repository listing.

## Technology stack

- **Runtime:** Node.js 18+ using JavaScript ES modules.
- **Package:** `citation-lens`, version 2.0.0 in the inspected `package.json`.
- **Hosting/configuration:** Vercel-style serverless API routes; root `vercel.json` is empty/default configuration.
- **External data:** Semantic Scholar API, with a configurable optional `S2_API_KEY`.
- **MCP interface:** JSON-RPC 2.0 over HTTP POST at `/api/mcp`.
- **License:** No root LICENSE file was present in the inspected root listing; reuse/redistribution terms are not established by the reviewed files.

## Core features

- Searches academic papers by title through Semantic Scholar.
- Displays a selected paper's citation lineage: its influential references (“builds on”) and citing papers (“cited by”).
- Supports walking the citation graph one hop at a time rather than recursively crawling an unbounded network.
- Exposes MCP tools `search_papers` and `get_citation_lineage` for AI agents.
- Uses bounded result counts for paper search and reference/citation retrieval, as shown in the API code.
- Provides a web interface and serverless API routes.

## Why and how it is useful

Citation Lens is useful for researchers who want to inspect the citation family around a paper or let an AI agent retrieve a paper's lineage through MCP. Its one-hop interaction model is designed to limit external API usage compared with an unrestricted multi-hop crawl.

## Evidence and verification status

- [Upstream README](https://github.com/kushaldave002/citation-lens/blob/master/README.md)
- [Package manifest](https://github.com/kushaldave002/citation-lens/blob/master/package.json)
- [MCP API route](https://github.com/kushaldave002/citation-lens/blob/master/api/mcp.js)
- [Search API route](https://github.com/kushaldave002/citation-lens/blob/master/api/search.js)
- [Vercel configuration](https://github.com/kushaldave002/citation-lens/blob/master/vercel.json)
- Verified: Node engine floor, package version, Vercel-style project structure, MCP method/tool names and Semantic Scholar query flow.
- **License caveat:** No root LICENSE was found in the inspected listing. Do not infer permission to reuse or redistribute the code from its public visibility; obtain clarification from the author before incorporating it into another project.
- **API caveat:** Results depend on Semantic Scholar coverage, rate limits and title matching. The README explains that unauthenticated requests share a rate-limited pool; an API key may improve quotas.
- Not verified: external API availability, citation accuracy, MCP interoperability, UI behavior, deployment or maintenance status.
