# microsoft/Resource2Skill

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/Resource2Skill](https://github.com/microsoft/Resource2Skill)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/Resource2Skill/blob/main/README.md)
- README blob SHA: 7456d3f2114e190b6e1637a87337eb8e002efdfa
- README bytes captured: 8024
- README truncated at capture limit: False
- Repository ID: 1236957585
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A general framework for distilling human-created multimodal resources into reusable, executable skills that AI agents can browse, compose, and run, validated across diverse domains including web, PowerPoint, Excel, Blender, CAD, Unreal Engine 5, and REAPER-based music production.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:36:59+00:00

### Short excerpt (up to 300 words)

> Use **Python 3.11** in

### README headings

- RESOURCE2SKILL: Distilling Executable Agent Skills from Human-Created Multimodal Resources
- Installation
- Model Configuration
- or, if your resource uses Entra ID / AAD instead of keys:
- AZURE_OPENAI_USE_AAD=1
- Quick Start
- list domains, then validate the one you want (web | ppt | excel | blender | reaper)
- run a case
- Examples per Domain
- Skills & Dataset
- 🧭 AgentOpt Series
- Citation
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> Use **Python 3.11** in

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 27,866,582 |
| JavaScript | 52,485 |
| CSS | 15,607 |
| HTML | 4,879 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: google-genai, jsonschema, lxml, mcp, mido, numpy, openpyxl, pdf2image, pillow, playwright, pretty_midi, pymupdf, python-dotenv, python-pptx, pyyaml, requests
- domains/blender/mcp_server/requirements.txt (capture: captured) — dependency clues: fastmcp
- domains/excel/mcp_server/requirements.txt (capture: captured) — dependency clues: mcp, openpyxl
- domains/ppt/mcp_server/requirements.txt (capture: captured) — dependency clues: Pillow, lxml, mcp, python-pptx
- domains/ppt/ppt_master_runtime/requirements.txt (capture: captured) — dependency clues: Pillow, PyMuPDF, beautifulsoup4, curl_cffi, ebooklib, edge-tts, flask, google-genai, mammoth, markdownify, nbconvert, numpy, openai, openpyxl, python-pptx, reportlab, requests, svglib
- domains/reaper/mcp_server/requirements.txt (capture: captured) — dependency clues: mcp, mido, pretty_midi

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 590
- Forks at capture: 68
- Last updated: 2026-12-06T08:54:56Z
- Last pushed: 2026-12-02T18:59:11Z
- Topics: agent-skills, agentopt, ai-agents, computer-use, llm-agents, multimodal, self-evolving-agents, skill-library

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/Resource2Skill)
- [README](https://github.com/microsoft/Resource2Skill/blob/main/README.md)
- [Issues](https://github.com/microsoft/Resource2Skill/issues)
- [Releases](https://github.com/microsoft/Resource2Skill/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
