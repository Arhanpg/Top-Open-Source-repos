# aws-samples/sample-data-assessment-for-ai-readiness

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-data-assessment-for-ai-readiness](https://github.com/aws-samples/sample-data-assessment-for-ai-readiness)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-data-assessment-for-ai-readiness/blob/main/README.md)
- README blob SHA: 7365f51148e00cd614ec2874e24ecff2e754cf89
- README bytes captured: 25496
- README truncated at capture limit: False
- Repository ID: 1354977324
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-15T08:57:24+00:00

### Short excerpt (up to 300 words)

> python3 -m pip install Python 3.10+ boto3 (pinned **Least-privilege grants**: Only specific

### README headings

- DAFM — Data for AI Readiness
- DAFM (Data-for-AI Fitness Model) Assessment Workbench
- Quick Start
- Prerequisites
- Clone the repo and cd into it — ALL commands below are run from the repo root
- Install the dafm package (this is what makes `python3 -m dafm ...` work)
- Single-Platform (AWS Only)
- 1. Deploy IAM role (one-time)
- 2. Declare profile (first run)
- 3. Run assessment
- 4. Generate dashboard
- Multi-Platform (AWS + Databricks)
- After AWS assessment completes, run the estate dashboard script
- (uses past AWS results + Databricks skill with uploaded documents)
- Using the Kiro Skills (Recommended)
- DAFM Assessment Skill
- DAFM Databricks Assessment Skill
- Scoring Model
- Multi-Platform Merge Logic
- DAFM Profile Dimensions
- Score Bands
- Project Structure
- Key Modules Explained
- Relevance Engine — Service Discovery (`dafm/relevance_engine/`)
- Collector & Pillar Assessors — The Assessment Engine (`dafm/collector.py`, `dafm/pillar_assessors/`)
- Scoring Engine (`dafm/scoring_engine/`)
- Dashboard (`dafm/dashboard/`)
- Multi-Platform Extension (`dafm/platform_segments/`, `dafm/scoring_engine/merge.py`)
- Multi-Platform Dashboard
- Tagging Taxonomy, TCO Indicator, and AI-Readiness Quadrant

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install the dafm package (this is what makes `python3 -m dafm ...` work)

> python3 -m pip install

### Technology and requirements: Requirements

> Python 3.10+ boto3 (pinned

### Limitations and security: Security Model

> **Least-privilege grants**: Only specific

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 790,719 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, hypothesis, pypdf, pytest, pyyaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 19
- Forks at capture: 5
- Last updated: 2026-12-01T20:29:22Z
- Last pushed: 2026-12-12T01:09:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-data-assessment-for-ai-readiness)
- [README](https://github.com/aws-samples/sample-data-assessment-for-ai-readiness/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-data-assessment-for-ai-readiness/issues)
- [Releases](https://github.com/aws-samples/sample-data-assessment-for-ai-readiness/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
