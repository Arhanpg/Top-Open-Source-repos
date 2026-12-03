---
repository: benedict2310/scientific-papers-mcp
url: https://github.com/benedict2310/scientific-papers-mcp
category: research-scientific-computing
subcategory: research-assistants
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, package.json and tsconfig.json inspected; no root LICENSE file found
---

# benedict2310/scientific-papers-mcp

**GitHub:** [https://github.com/benedict2310/scientific-papers-mcp](https://github.com/benedict2310/scientific-papers-mcp)  
**Category:** Research and scientific computing / scientific literature MCP server  
**Default branch:** `main`  
**Audit status:** Manual static review of the Node/TypeScript MCP server, academic-source integrations, package metadata and TypeScript configuration. No provider API, full-text fetch or MCP client session was run.

## Technology stack

- **Runtime:** Node.js 18+ with TypeScript, ESM modules and a TypeScript build.
- **Package:** `@futurelab-studio/latest-science-mcp`, version 0.1.40 in the inspected `package.json`.
- **MCP:** `@modelcontextprotocol/sdk` with Zod input schemas.
- **HTTP/parsing:** Axios, Cheerio and pdf-parse.
- **Logging/testing:** Winston, Vitest, ESLint and TypeScript compiler.
- **License:** `package.json` declares MIT, but no root LICENSE file was present in the inspected root listing.

## Core features

- Provides LLMs with access to six scholarly-source families: arXiv, OpenAlex, PubMed Central, Europe PMC, bioRxiv/medRxiv and CORE.
- Supports fetching recent papers by source/category and searching by title, abstract, author or full text where supported.
- Retrieves metadata for individual papers and performs citation-oriented queries using OpenAlex.
- Extracts full text through source-specific and fallback strategies.
- Includes category discovery, per-source rate limiting and DOI resolution using fallback sources identified in the README.
- Exposes both MCP tools and a command-line interface.

## Why and how it is useful

Scientific Papers MCP is useful for research assistants and coding agents that need to discover papers, retrieve metadata, collect paper text and follow citations from a tool interface. It can provide literature-search capabilities inside MCP-compatible clients without requiring each agent to implement separate integrations for every scholarly provider.

## Evidence and verification status

- [Upstream README](https://github.com/benedict2310/scientific-papers-mcp/blob/main/README.md)
- [Package manifest](https://github.com/benedict2310/scientific-papers-mcp/blob/main/package.json)
- [TypeScript configuration](https://github.com/benedict2310/scientific-papers-mcp/blob/main/tsconfig.json)
- [Source tree](https://github.com/benedict2310/scientific-papers-mcp/tree/main/src)
- Verified: Node engine floor, package/version, MCP SDK, API/parsing dependencies, source-provider list, CLI/build scripts and package manifest's MIT declaration.
- **License caveat:** The package manifest declares MIT, but no root LICENSE file was found in the inspected listing. Confirm the intended distribution terms with the maintainer before redistributing.
- **Coverage caveat:** The README's source counts, coverage, extraction-success and response-time figures are project claims and were not independently measured. Availability and API quotas differ between providers.
- **Content caveat:** Full-text availability is constrained by publisher/open-access terms and the source provider. A paper record does not imply that its full text can legally or technically be downloaded.
- Not verified: API reliability, source coverage, text-extraction success rate, rate-limit behavior, citation accuracy or MCP interoperability.
