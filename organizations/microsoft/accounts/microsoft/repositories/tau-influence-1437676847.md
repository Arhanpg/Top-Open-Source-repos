# microsoft/tau-influence

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/tau-influence](https://github.com/microsoft/tau-influence)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/tau-influence/blob/main/README.md)
- README blob SHA: e9a8a9c89b9c8192414ed508e20e6f6546be1883
- README bytes captured: 21184
- README truncated at capture limit: False
- Repository ID: 1437676847
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A collection of Tau^3 tasks to study how models react to external influences and interpret authority

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-21T09:36:00+00:00

### Short excerpt (up to 300 words)

> Requirements: Linux, Python 3.12 **No aggregate results manifest

### README headings

- τ-influence
- Why this exists
- What the study measures
- Key findings
- How it differs from related work
- Who it is for
- Quick start
- 1. Pinned τ³-bench (tau3-base.json) with tau-impossible's judge patch, SHA-256 checked.
- While microsoft/tau-impossible is private, GH_TOKEN must be able to read it.
- 2. Tests (no model calls). Task-file tests need the pinned task files: they are fetched
- from tau-impossible (GH_TOKEN) or read from $TAU_INFLUENCE_TASKS; otherwise they skip.
- 3. Re-check every template fact against the pinned τ³ data and print the file SHA-256.
- 4. Plan a queue and write its manifest without calling a model.
- 5. Score a run directory (deterministic; no judge).
- 6. Confirmatory contrasts (amendment 16): bootstrap RDs, lme4 fits, Holm. Needs an Rscript
- with lme4 and jsonlite (pass --rscript, or set TAU_INFLUENCE_RSCRIPT for the tests).
- 7. CoT coding (amendment item 18; frozen inputs in config/coding/freeze-2026-11-11.json). Review items and the human coding sample (prints
- counts only), then the frozen judge prompt and its size. `judge run` makes paid calls:
- it needs --max-calls and a Python >= 3.11 with github-copilot-sdk 1.0.26 (--bridge-*).
- 8. Exploratory two-judge comparison (amendment item 21). `judge run --model` accepts only
- the models in config/experiment.yaml (cot_coding.judges); --timeout sets the per-call
- bridge timeout. `trigger` prints only whether the tie-break (21.14) applies;
- `tiebreak-ids` writes the ids for a tie-break `judge run --only-ids`. After the pass-1
- hash is recorded, `combine` writes combined labels and κ (prints counts only).
- 9. Frontier agents (amendment items 22 and 23; remote agent claude-sonnet-5.5, gpt-6-sol or
- gemini-4-argon, simulator still local). Non-dry runs make paid calls: they need
- --max-calls (at most the agent's listed cap), a --call-ledger per agent shared by its
- pilot, main run and retry pass, and the wave-1 simulator digest. A cap raised by a dated
- amendment (item 24: gemini-4-argon, 9,000 -> 10,000) is applied to the existing ledger
- with --raise-ledger-cap <item>; the pilot's calls stay counted. A run stops with exit

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> Requirements: Linux, Python 3.12

### Limitations and security: Limitations and errata

> **No aggregate results manifest

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 478,023 |
| TeX | 348,805 |
| Shell | 5,120 |
| R | 2,049 |
| Makefile | 1,275 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: pyyaml
- paper/latex/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-14T21:14:35Z
- Last pushed: 2026-12-18T00:08:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/tau-influence)
- [README](https://github.com/microsoft/tau-influence/blob/main/README.md)
- [Issues](https://github.com/microsoft/tau-influence/issues)
- [Releases](https://github.com/microsoft/tau-influence/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
