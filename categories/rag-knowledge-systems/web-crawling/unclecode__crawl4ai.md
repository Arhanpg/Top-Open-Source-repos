---
repository: unclecode/crawl4ai
url: https://github.com/unclecode/crawl4ai
category: rag-knowledge-systems
subcategory: web-crawling
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, pyproject.toml and Apache-2.0 LICENSE inspected
---

# unclecode/crawl4ai

**GitHub:** [https://github.com/unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)  
**Category:** RAG and knowledge systems / LLM-friendly web crawler and scraper  
**Default branch:** `main`  
**Audit status:** Manual static review of the Python crawler package, browser automation dependencies, extraction integrations and license. No browser crawl or hosted API request was executed.

## Technology stack

- **Language/runtime:** Python 3.10+.
- **Package:** `Crawl4AI` Python package with dynamic version metadata and a setuptools build.
- **Browser/HTML processing:** Playwright and Patchright, lxml, BeautifulSoup, aiohttp and HTTPX.
- **Extraction/LLM integrations:** Pydantic, LiteLLM-derived package, BM25 ranking, NLTK and optional Transformers/SentenceTransformers/Torch extras.
- **CLI:** `crwl` plus setup/doctor/model-loader commands.
- **License:** Apache-2.0.

## Core features

- Crawls websites and converts browser-visible content into clean Markdown for LLM/RAG pipelines.
- Supports structured JSON extraction with Pydantic-style schemas.
- Uses browser automation for JavaScript-heavy pages, with support for stealth/browser options through its dependencies.
- Provides asynchronous crawling and extraction workflows.
- Supports optional PDF, transformer and embedding-related dependency groups.
- Provides a self-hostable Python/Docker crawler and a separate hosted Crawl4AI Cloud API for scraping, extraction and search.

## Why and how it is useful

Crawl4AI is useful for RAG pipelines and AI agents that need to collect web content, convert it into a model-friendly representation and optionally extract structured fields. Its local Python API and Docker workflows let developers control the crawling pipeline, while the hosted API is a separate option for managed crawling.

## Evidence and verification status

- [Upstream README](https://github.com/unclecode/crawl4ai/blob/main/README.md)
- [Python package metadata](https://github.com/unclecode/crawl4ai/blob/main/pyproject.toml)
- [LICENSE](https://github.com/unclecode/crawl4ai/blob/main/LICENSE)
- [Official documentation](https://docs.crawl4ai.com/)
- Verified: Python minimum, browser/network dependencies, optional extras, CLI entry points, beta classifier and Apache-2.0 license.
- **Maturity caveat:** The inspected `pyproject.toml` classifies the package as Beta. Validate API and dependency changes against the version you pin.
- **Cloud boundary:** The README now presents Crawl4AI Cloud as a hosted API, while this repository contains the Apache-2.0 crawler. Cloud service availability, API limits and terms are separate from the local open-source code.
- **Crawling caveat:** Browser-based crawling can execute page scripts and follow links. Use domain allowlists, request/rate limits, isolated browser environments and appropriate legal authorization.
- Not verified: extraction quality, browser stability, JavaScript coverage, structured output accuracy, crawl throughput or production deployment.
