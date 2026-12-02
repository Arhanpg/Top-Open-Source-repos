# Batch 2 — Codex Execution Prompt Guide

**Catalogue:** [Arhanpg/Top-Open-Source-repos](https://github.com/Arhanpg/Top-Open-Source-repos)  
**Branch:** `main`  
**Source:** *Global Open-Source Discovery and Engineering Intelligence Report: Batch 1* (111 pages; snapshot December 2, 2026)  
**Scope:** all **237** repositories in `discovery/REPOSITORY-DISCOVERY-QUEUE.csv`.

## Objective

Continue the category-first engineering knowledge base. Manually verify every one of the 237 Batch 1 candidates, improve its existing Markdown dossier **in place**, update the queue and category indexes, and commit the work to `main`.

The catalogue already contains 292 distinct category dossiers: 55 Batch 1 static technical dossiers plus 237 discovered candidates. The 237 currently have 221 preliminary README summaries and 16 README-access-pending records. Those 237 records are the Batch 2 work queue; do not create duplicate dossier files or count a README-only summary as a completed technical audit.

## Hard constraints

1. Process all 237 CSV entries; do not stop after a sample or only the most popular repositories.
2. Preserve the existing 20 category folders and subcategory locations. Find each current dossier using the category index and repository front matter, then update it at its existing path. For example, place Indic ASR work under the existing Indian/multilingual `asr` or `asr-fine-tuning` subcategories rather than creating an unrelated duplicate folder.
3. Do not delete, move, rename, or overwrite unrelated content under `organizations/`, `scripts/`, `tests/`, `config/`, or existing workflow files.
4. This is a manual documentation and research task. **Do not add or configure GitHub Actions, scheduled jobs, bots, automated agents, or background monitoring.** Do not modify any upstream repository.
5. Do not fabricate facts, technologies, licenses, model capabilities, supported languages, benchmarks, adoption, releases, activity or security claims. A missing fact must be marked unknown / not verified.
6. Keep all 55 Batch 1 audit dossiers and their classification intact. Do not silently upgrade their audit status or copy them as new files.
7. Work in small resumable groups, e.g. 20–30 repositories per pass, but continue through the complete queue. Record blockers and move to the next row instead of abandoning the batch.

## Start by validating the catalogue

- Pull latest `main`; inspect root `README.md`, `categories/README.md`, all 20 category README indexes, `docs/BATCH-1-AUDITED-REPOSITORIES-2026-12-02.md`, and the CSV.
- Check there are 237 queue rows, 237 distinct canonical repository identities (case-insensitive), and the category counts below sum to 237.
- For every row resolve exactly one current dossier path from its category index. Confirm that it belongs to the stated category and is not one of the 55 audited Batch 1 records.
- If any report queue row is absent from the CSV, add it. If the category index, actual path or repository front matter disagrees, investigate and reconcile without losing the original source-report identity.
- Treat the supplied Batch 1 report as the historical source of the candidate list. Recheck current facts against today's upstream primary sources.

## Batch 2 queue — category counts

| # | Category | Repositories |
|---:|---|---:|
| 1 | Artificial Intelligence and Machine Learning | 10 |
| 2 | LLMs and Foundation Models | 6 |
| 3 | AI Agents and Agentic Systems | 10 |
| 4 | RAG and Knowledge Systems | 15 |
| 5 | AI Automation and Workflows | 14 |
| 6 | AI Coding and Software Engineering Tools | 14 |
| 7 | Web Development | 10 |
| 8 | Backend Engineering | 11 |
| 9 | Android and Mobile Development | 20 |
| 10 | Data Engineering and Data Science | 11 |
| 11 | Computer Vision and Multimedia | 7 |
| 12 | Indian-Language and Multilingual Technology | 20 |
| 13 | Databases and Storage | 5 |
| 14 | DevOps, Cloud and Infrastructure | 16 |
| 15 | Cybersecurity and Defensive Security | 16 |
| 16 | Developer Productivity and Utilities | 17 |
| 17 | Desktop and Self-Hosted Software | 14 |
| 18 | Robotics, Embedded Systems and IoT | 8 |
| 19 | Research and Scientific Computing | 7 |
| 20 | Emerging and Other Valuable Technologies | 6 |
| **Total** | **20 categories** | **237** |

The CSV is the authoritative row-level queue. It contains the full canonical OWNER/REPOSITORY list, old slug aliases where explicitly known, and report lifecycle warnings for Flowise and Aider. Preserve the CSV row order for traceability, though processing order may be optimized for efficient research.

## Repository research method (each of 237)

For each repository:

1. **Identity and current state:** open the canonical GitHub repository; confirm the owner/repository, visibility, default branch, description, archive/fork state, and whether the report URL redirects or has been transferred. Follow redirects only after verifying the destination is the same project. Record previous slugs as aliases; known examples include `facebook/docusaurus → meta/docusaurus` and `vikhyat/moondream → m87-labs/moondream`.
2. **README and official documentation:** inspect the current README and official project docs. Use them to establish the actual problem solved, core functions, supported platforms, installation path and documented use cases.
3. **Build manifests and dependency evidence:** inspect the actual manifests and relevant lock/configuration files when available: `pyproject.toml`, requirements files, `package.json`, Maven `pom.xml`, Gradle files, `go.mod`, `Cargo.toml`, `CMakeLists.txt`, Dockerfiles, Helm charts, workflow configs, etc. Separate languages from frameworks, libraries, runtimes, databases and infrastructure. A language statistic or file extension alone does not prove a framework.
4. **Selected source inspection:** where useful, inspect a small number of implementation files to substantiate architecture or a key feature. Log the exact paths inspected. Do not imply an exhaustive source-code audit when only selected files were reviewed.
5. **Lifecycle and risk checks:** verify release history, archived/read-only status, deprecation and EOL notices, SECURITY.md, GitHub advisories and license files. Check code, model weights, data and docs licenses separately when they differ. An empty advisory list does not prove software is secure.
6. **Evidence log:** record audit date and direct URLs for README, docs, manifests, releases, license and security evidence that were actually opened.
7. **Access failure:** retry reasonable canonical, README and raw file routes. If access remains unavailable, preserve the dossier and record the actual limitation/error. Never fill missing fields using the project name or assumptions.

Use the primary repository and vendor/project documentation as the basis of claims. Secondary articles, package registries and community discussions may corroborate, but must be clearly distinguished from maintainer claims.

## Required compact Markdown dossier

Update the current dossier in its existing category/subcategory folder. Preserve useful existing detail, evidence links, report context and all lifecycle/security/license warnings. Make the four requested fields prominent: **Technology stack, Core features, GitHub repository link, and Why/how useful**.

Use this concise structure (additional sections are allowed when useful):

```markdown
---
repository: owner/repository
url: https://github.com/owner/repository
category: existing-category-slug
subcategory: existing-subcategory-slug
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
batch: 2
audit_date: YYYY-MM-DD
audit_status: batch2_verified | readme_review_only | insufficient_evidence | inaccessible | redirected
previous_repository_slug: null
---

# owner/repository

**GitHub:** [https://github.com/owner/repository](https://github.com/owner/repository)

## Technology stack
- Languages:
- Frameworks and libraries:
- Build and package tools:
- Runtimes, databases and infrastructure:
- Evidence inspected:

## Core features
- Concrete, documented capability.
- Concrete, documented capability.
- Note important supported platforms, model/task or integration boundaries where verified.

## Why and how it is useful
Explain the engineering problem addressed, who benefits, and representative use cases or integrations. Keep maintainer-documented claims separate from clearly labelled engineering interpretation.

## Evidence and verification status
- README and official documentation inspected:
- Manifests or source files inspected:
- License / model-weight / dataset terms:
- Lifecycle, security or maintenance caveats:
- What remains unverified:
- Audit date:
```

Do not pad files with generic filler. If the README is inaccessible, say so; do not invent features or a stack. If only the README was inspected, make the limitations explicit.

## Strict audit status meanings

- `batch2_verified`: repository identity and README plus relevant official docs and at least one applicable manifest/build file have been inspected; the central technology-stack and feature claims have evidence.
- `readme_review_only`: repository and README were inspected, but manifest/build evidence or deeper corroboration could not be obtained.
- `insufficient_evidence`: repository exists, but available sources do not support a meaningful technology/features/usefulness summary.
- `inaccessible`: canonical repo and reasonable alternate source paths could not be accessed.
- `redirected`: identity moved; verify the destination, update canonical OWNER/REPOSITORY, preserve the former slug, and use `batch2_verified` or another substantive status after completing review. Do not leave a transferred repo permanently as merely redirected if the new canonical project can be audited.
- Record archived/EOL status as an explicit lifecycle warning in front matter/body; do not present archived code as an actively maintained production choice.

Never state that compilation, tests, security scans, runtime execution, deployment or benchmarks were performed unless Codex actually performed them and records the commands, environment and results. Static documentation inspection is not execution testing.

## Special attention

- **Indian and multilingual technology receives equal priority** with all other categories. Review ASR, streaming ASR, speech datasets, TTS, translation, OCR, NLP, evaluation suites, Indic LLM tooling, MCP integrations and language normalization. Do not privilege any single Indian language; cover the language set the project itself documents (e.g. Hindi, Tamil, Telugu, Kannada, Marathi, Bengali and others) without assuming support.
- **ASR:** distinguish recognition model, fine-tuning toolkit, inference server, dataset and evaluation repo. Record streaming/chunking/latency claims only if the README/docs support them. Separate language coverage from dialect coverage.
- **AI/LLM:** separate model weights from code licenses; document hardware requirements only from official sources.
- **Security:** report exploit/testing scope accurately. Do not claim a tool catches all attacks or that absence of CVEs means safe.
- **Archived / EOL:** the source report flags FlowiseAI/Flowise as EOL in August 2026 and Aider-AI/aider as inactive since May 2026; verify the present repository state and releases rather than copying the stale status blindly.
- **License:** inspect the actual LICENSE file and model/data terms. If unavailable or ambiguous, say `unknown / not verified`. Flag AGPL, BUSL, non-commercial and source-available terms clearly.
- **Metrics:** omit volatile star counts unless refreshed and dated. The compact dossier does not require popularity scores.

## Update the catalogue consistently

After each batch:
- Update the corresponding row's `batch2_status`, `audit_date` and short evidence note in `discovery/REPOSITORY-DISCOVERY-QUEUE.csv`.
- Retain category number, category name, canonical repo and alias columns. Add columns only if the entire CSV is updated consistently.
- Update that category's `categories/<category-slug>/README.md`: repository links, status labels and summary counts must match the actual dossier states.
- Update `categories/README.md` aggregate totals and the Batch 2 progress summary. Keep the 55 Batch 1 static audit count separate from Batch 2 statuses.
- Maintain subcategory organization. Do not move records just to force broad buckets such as AI/ML/ASR when a clear existing taxonomy path already exists.
- Fix broken relative links encountered in the edited category index only when the correct destination can be verified.

## Completion gates — all must pass

1. Exactly 237 queue rows; no duplicates; every row ends with a terminal Batch 2 status or a clearly recorded blocker.
2. Every one of the 237 records has a matching existing Markdown dossier path. All dossiers include the repository link and the requested stack/features/usefulness sections, even when their content honestly states evidence is unavailable.
3. Every factual stack/feature/license/lifecycle claim is traceable to an inspected primary-source URL.
4. Each of the 20 category indexes reconciles with file paths and status counts.
5. The 55 Batch 1 static audit dossiers and register links are unchanged in status and remain intact.
6. Validate relative links and CSV consistency. Run existing repo-local tests/checkers only where relevant; do not introduce automation infrastructure.
7. Inspect `git diff --check` and the full diff for unwanted edits. Do not bulk-rewrite company inventory folders.
8. Commit and push documentation changes to `main` in meaningful category-sized commits. Verify the remote head and commit SHA.

## Suggested batching

Use manageable research groups and keep the queue resumable, e.g.:
- Group 1: AI/ML, LLMs, agents, RAG.
- Group 2: automation, coding tools, web, backend.
- Group 3: Android/mobile, data, vision, Indian/multilingual/ASR.
- Group 4: databases, infrastructure, security, utilities.
- Group 5: desktop/self-hosted, robotics, research, emerging.

You may change the order to follow source availability, but never omit a queue row. Keep the CSV and category indexes updated after each group so work can resume reliably.

## Final report to the user

Report:
- Repositories processed / 237.
- Counts per exact terminal status (`batch2_verified`, `readme_review_only`, `insufficient_evidence`, `inaccessible`).
- Archived/EOL warnings and redirects resolved.
- 20-category completion table.
- Dossier paths updated, commits and verified remote SHAs.
- Checks actually run and their outcomes.
- Unresolved blockers and exact repositories affected.

Do not claim Batch 2 is complete while any queue entry is skipped or lacks a documented terminal state.

**Begin now: validate the 237-row CSV against the 20 category indexes, inspect the first record, and continue the work through all 237. Do not merely return a plan.**
