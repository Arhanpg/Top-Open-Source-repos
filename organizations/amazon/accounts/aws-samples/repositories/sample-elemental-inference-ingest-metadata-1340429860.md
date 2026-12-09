# aws-samples/sample-elemental-inference-ingest-metadata

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-elemental-inference-ingest-metadata](https://github.com/aws-samples/sample-elemental-inference-ingest-metadata)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-elemental-inference-ingest-metadata/blob/main/README.md)
- README blob SHA: cf9a7e6190bca1fc9addfaea7b06025178bfb4f1
- README bytes captured: 29280
- README truncated at capture limit: False
- Repository ID: 1340429860
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A Python sample showing how to ingest media into AWS Elemental Inference and retrieve the metadata it produces — smart crop, smart subtitles, and event clipping.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:13:12+00:00

### Short excerpt (up to 300 words)

> Elemental Inference produces different python -m venv .venv **Python 3.9+** for cropping Only the **smart-crop** metadata

### README headings

- Elemental Inference — Python ingest & metadata sample
- Supported features
- What you'll learn
- End-to-end flow
- Prerequisites
- Required IAM permissions
- Install
- Usage
- Smart crop (default): per-frame crop center points as JSON
- Event clipping: push-based -- ingests, then prints the EventBridge rule to
- subscribe with (-o is unused; nothing is written locally)
- Smart subtitles: not yet in the public SDK -- exits with a clear message
- until a boto3 that exposes it ships (see "Supported features" above)
- Output
- Event clipping (EventBridge)
- Debugging
- Project layout
- How the pieces map to the API
- Tests
- or run a single test file directly, no pytest needed:
- Optional helper: parsing saved subtitles
- -> [SubtitleCue(start="00:00:00.160", end="00:00:00.400", text="Have"), ...]
- Integration notes
- Does Inference store metadata, or must I poll per-upload?
- How this differs from a live encoder
- Not covered here (production considerations)
- Other limitations of this sample
- Troubleshooting

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Supported features

> Elemental Inference produces different

### Getting started and usage: Install

> python -m venv .venv

### Technology and requirements: Prerequisites

> **Python 3.9+** for cropping

### Limitations and security: Other limitations of this sample

> Only the **smart-crop** metadata

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 84,044 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, defusedxml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-14T15:00:46Z
- Last pushed: 2026-08-24T01:07:56Z
- Topics: aws, aws-elemental, elemental-inference, media, python, sample, smart-crop, subtitles, video

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-elemental-inference-ingest-metadata)
- [README](https://github.com/aws-samples/sample-elemental-inference-ingest-metadata/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-elemental-inference-ingest-metadata/issues)
- [Releases](https://github.com/aws-samples/sample-elemental-inference-ingest-metadata/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
