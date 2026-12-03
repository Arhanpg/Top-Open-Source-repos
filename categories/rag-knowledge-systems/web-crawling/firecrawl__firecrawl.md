---
repository: firecrawl/firecrawl
url: https://github.com/firecrawl/firecrawl
category: rag-knowledge-systems
subcategory: web-crawling
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, apps/api/package.json and AGPL-3.0 LICENSE inspected
---

# firecrawl/firecrawl

**GitHub:** [https://github.com/firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)  
**Category:** RAG and knowledge systems / web crawling and agent-ready content extraction  
**Default branch:** `main`  
**Audit status:** Manual static review of the web-data ingestion service, TypeScript API package, local/self-hosted/cloud product boundaries and AGPL license. No website crawl, local server or API workflow was executed.

## Technology stack

- **Core server:** TypeScript/JavaScript Node.js monorepo; the inspected API package is `firecrawl-scraper-js`.
- **API organization:** The API package exports scrape, crawl, search, HTTP, queue, Redis, telemetry and type modules.
- **Runtime infrastructure:** The repository contains an API application and self-hosting deployment files, including Docker Compose.
- **Client tooling:** CLI, SDKs and agent-oriented skill/workflow material are included in the repository.
- **License:** GNU Affero General Public License v3.0 (AGPL-3.0) for the inspected repository LICENSE.

## Core features

- Scrapes web pages and converts their content into clean Markdown or structured data for downstream LLM/RAG use.
- Provides crawling workflows for following links and collecting multiple pages from a site.
- Offers URL mapping and search capabilities through the Firecrawl API surface described by the README.
- Handles JavaScript-heavy and dynamic pages through browser-based extraction workflows.
- Provides a local CLI/binary workflow, a self-hosted API server and a separate hosted Firecrawl Cloud service.
- Exposes API/SDK tooling suitable for integrating web content retrieval into AI agents.

## Why and how it is useful

Firecrawl is useful when a RAG system or AI agent needs current information from websites rather than static uploaded documents. It can collect pages, normalize content into Markdown and structured results, and provide a consistent API layer for crawling and search workflows.

## Evidence and verification status

- [Upstream README](https://github.com/firecrawl/firecrawl/blob/main/README.md)
- [API package manifest](https://github.com/firecrawl/firecrawl/blob/main/apps/api/package.json)
- [LICENSE](https://github.com/firecrawl/firecrawl/blob/main/LICENSE)
- [Self-hosting guide](https://github.com/firecrawl/firecrawl/blob/main/SELF_HOST.md)
- Verified: local/cloud/self-hosted product descriptions, API export map, package scripts and AGPL-3.0 license.
- **License caveat:** The inspected root LICENSE is AGPL-3.0. Network use of a modified AGPL-covered service can trigger source-offer obligations; review the exact files, modifications and service model before offering a modified hosted service.
- **Product boundary:** The repository contains Firecrawl Local and self-hosted server code; Firecrawl Cloud and its additional hosted features are a separate service with separate availability/pricing/terms. Do not assume every hosted feature is included in a self-hosted deployment.
- **Crawling caveat:** Crawl only sites and content you are authorized to access. Respect robots instructions, rate limits, authentication boundaries, copyright and privacy requirements; validate URL allowlists and egress controls when deploying a crawler.
- Not verified: crawl coverage, extraction fidelity, browser behavior, throughput, provider availability, self-host deployment or production security.
