# microsoft/vivaglint_py

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/vivaglint_py](https://github.com/microsoft/vivaglint_py)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/vivaglint_py/blob/main/README.md)
- README blob SHA: 4acd8571007c59e50bda6395547ea1ff52008236
- README bytes captured: 5004
- README truncated at capture limit: False
- Repository ID: 1210605092
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Python package for analyzing Viva Glint survey data with comprehensive statistical tools and organizational insights.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:15:02+00:00

### Short excerpt (up to 300 words)

> **vivaglint** simplifies the analysis pip install vivaglint **Dependencies:** By default, this package

### README headings

- vivaglint <img src="man/figures/vivaglint-badge.png" align="right" height="138" alt="vivaglint" />
- Overview
- Installation
- Quick Start
- Load and validate your Glint CSV export
- Summarise all questions
- Three export modes — pick whichever matches the question you want to ask.
- Inputs you don't pass are read from env vars (GLINT_SURVEY_UUID,
- GLINT_CYCLE_ID, GLINT_MODE, GLINT_START_DATE, GLINT_END_DATE). The default
- column mappings match the standard Glint API export, so typical calls need
- no column arguments.
- Cycle mode (single survey cycle):
- Survey mode (every cycle of one survey, returned as a dict):
- Date-range mode (every survey active in the window, returned as a dict):
- Any of the above can also persist the raw zip alongside the parsed data
- by setting save_zip_to (or the GLINT_SAVE_ZIP_TO env var):
- Or skip the parse entirely if you only want the zip on disk
- (save_zip_to is required when parse=False):
- Key Capabilities
- Documentation
- Data Privacy & Security
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> **vivaglint** simplifies the analysis

### Getting started and usage: Installation

> pip install vivaglint **Dependencies:**

### Limitations and security: Data Privacy & Security

> By default, this package

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 192,541 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: factor_analyzer, matplotlib, numpy, pandas, pytest, rapidfuzz, requests, responses, scipy, seaborn, sphinx, sphinx-rtd-theme

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 4
- Last updated: 2026-07-06T16:07:15Z
- Last pushed: 2026-07-06T16:07:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/vivaglint_py)
- [README](https://github.com/microsoft/vivaglint_py/blob/main/README.md)
- [Issues](https://github.com/microsoft/vivaglint_py/issues)
- [Releases](https://github.com/microsoft/vivaglint_py/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
