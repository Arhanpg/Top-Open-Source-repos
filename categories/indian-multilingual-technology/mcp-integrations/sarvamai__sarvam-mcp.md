---
repository: sarvamai/sarvam-mcp
url: https://github.com/sarvamai/sarvam-mcp
category: indian-multilingual-technology
subcategory: mcp-integrations
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: README, pyproject.toml, LICENSE and tool catalog inspected
---

# sarvamai/sarvam-mcp

**GitHub:** [https://github.com/sarvamai/sarvam-mcp](https://github.com/sarvamai/sarvam-mcp)  
**Category:** Indian-language and multilingual technology / MCP integrations  
**Default branch:** `main`  
**Audit status:** Manual static review of documentation, package metadata and license. No MCP client session or hosted API call was executed.

## Technology stack

- **Language/runtime:** Python 3.11+; cross-platform macOS, Windows and Linux.
- **MCP runtime:** FastMCP (declared dependency `fastmcp>=0.4.0`).
- **Networking / async:** HTTPX, WebSockets and AnyIO.
- **Data / validation:** Pydantic and Packaging.
- **Packaging:** Hatchling; `pyproject.toml` defines the `sarvam-mcp` package and `sarvam-mcp` console entry point.
- **Development:** Pytest, pytest-asyncio, pytest-httpx, Ruff and mypy optional dependencies.
- **License:** MIT; project metadata classifies the project as Beta.

## Core features

- Exposes Sarvam hosted model APIs as MCP tools for MCP-aware clients including Claude Desktop/Code, Cursor, Windsurf and Zed.
- Speech tools: short-clip STT, asynchronous batch STT, realtime WebSocket STT, Dictate, TTS streaming and instant voice cloning.
- Text tools: translation, transliteration and language/script identification.
- Model tools: chat completions (V1/V2), Responses API, model listing, embeddings (when provisioned) and Prism Decisions.
- Document tools: OCR/parse to Markdown/HTML/JSON, schema extraction, classification, splitting, document translation and audio/video dubbing jobs.
- Higher-level workflows chain calls for voice response, dubbing, localization and audio recall/summarization.
- Separates runtime tools (`sarvam_tools_*`, which call the hosted API) from build-time/code-generation helpers (`sarvam_code_*`).

## Why and how it is useful

Sarvam MCP makes Sarvam's Indian-language speech, translation, LLM and document capabilities available to agent clients through the Model Context Protocol. It is useful when building coding agents, research assistants, multilingual support agents or voice workflows that need to call hosted Sarvam APIs without writing a custom connector for every client.

## Evidence and verification status

- [Upstream README](https://github.com/sarvamai/sarvam-mcp/blob/main/README.md)
- [pyproject.toml](https://github.com/sarvamai/sarvam-mcp/blob/main/pyproject.toml)
- [LICENSE](https://github.com/sarvamai/sarvam-mcp/blob/main/LICENSE)
- Verified: Python requirement, MCP package entry point, dependencies, documented tool groups, client configuration examples and MIT license.
- **API dependency:** A valid Sarvam API key is required for runtime API calls; the MCP server itself is not an offline substitute for model weights.
- **Deprecation caveat:** README labels the text-analytics runtime tool as a retired endpoint kept only as a stub that raises; do not build new workflows around that stub.
- Not verified: tool-by-tool live behavior, user data handling for hosted APIs, API quotas, current model quality or end-to-end client compatibility.
