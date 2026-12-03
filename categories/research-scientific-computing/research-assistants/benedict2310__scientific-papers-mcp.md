---
repository: benedict2310/scientific-papers-mcp
url: https://github.com/benedict2310/Scientific-Papers-MCP
category: research-scientific-computing
subcategory: research-assistants
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_source_verified
audit_date: 2026-12-04
verification_scope: README, package.json, tsconfig.json, MCP server, fetch-content tool and rate-limiter source inspected; no root LICENSE found
---

# benedict2310/scientific-papers-mcp

**GitHub:** [https://github.com/benedict2310/Scientific-Papers-MCP](https://github.com/benedict2310/Scientific-Papers-MCP)  
**Category:** Research and scientific computing / scientific literature MCP server  
**Default branch:** `main`  
**Audit status:** Source-backed static review of the TypeScript MCP server, CLI, source adapters, rate limiter and npm metadata. No build, API integration, MCP client session or paper retrieval was executed.

## Technology stack

- **Runtime:** Node.js 18+ with TypeScript and ESM modules.
- **Package:** `@futurelab-studio/latest-science-mcp`, version 0.1.40 in the inspected `package.json`.
- **MCP implementation:** Model Context Protocol SDK with Zod input schemas.
- **Dependencies:** Axios, Cheerio, pdf-parse, Winston and Zod; Vitest and TypeScript are included for development/testing.
- **Data-source adapters:** arXiv, OpenAlex, PubMed Central, Europe PMC, bioRxiv/medRxiv and CORE.
- **Interfaces:** MCP server over stdio and a separate CLI path.
- **License:** `package.json` declares MIT, but no root LICENSE file was found in the inspected repository listing.

## Core features

- Lists research categories from supported academic sources.
- Fetches recent papers and searches metadata by title, abstract, author or other supported fields.
- Retrieves paper metadata and available full-text content, including PDF extraction paths.
- Provides citation/top-cited discovery using OpenAlex and DOI-resolution fallbacks through Unpaywall, Crossref and Semantic Scholar, as described in the README.
- Implements per-source token-bucket rate limiting.
- Exposes research-paper retrieval as MCP tools for coding/research agents and as a CLI for direct use.
- README advertises support for six academic sources and more than one hundred categories.

## Why and how it is useful

Scientific Papers MCP is useful for research assistants that need to discover recent literature, retrieve metadata and available full text, or search across multiple academic repositories without implementing each source API separately. Its stdio MCP interface lets an agent incorporate literature retrieval into a larger research workflow.

## Evidence and verification status

- [Upstream README](https://github.com/benedict2310/Scientific-Papers-MCP/blob/main/README.md)
- [package.json](https://github.com/benedict2310/Scientific-Papers-MCP/blob/main/package.json)
- [TypeScript configuration](https://github.com/benedict2310/Scientific-Papers-MCP/blob/main/tsconfig.json)
- [MCP server source](https://github.com/benedict2310/Scientific-Papers-MCP/blob/main/src/server.ts)
- [Fetch-content tool](https://github.com/benedict2310/Scientific-Papers-MCP/blob/main/src/tools/fetch-content.ts)
- [Rate limiter](https://github.com/benedict2310/Scientific-Papers-MCP/blob/main/src/core/rate-limiter.ts)
- Verified: npm version/engine, TypeScript compiler configuration, MCP tools, six adapter modules, source-level token-bucket rate limiting and MIT declaration in package metadata.
- **License caveat:** The package manifest declares MIT, but the checked repository root has no LICENSE file. Confirm the intended license with the maintainer before relying on MIT redistribution rights.
- **Coverage/quality caveat:** Claims such as “200M+ papers”, “over 90% extraction success” and sub-15-second fetch time are README-maintainer claims. They were not independently reproduced; source APIs may return metadata-only records or restrict full-text access.
- **Rate-limit caveat:** The source's token-bucket logic has a special path that allows unknown source names by default; the six configured source keys should be verified before adding new adapters.
- Not verified: package build, full-text extraction quality, API coverage, rate-limit behavior under concurrency, MCP interoperability, latency or accuracy.
