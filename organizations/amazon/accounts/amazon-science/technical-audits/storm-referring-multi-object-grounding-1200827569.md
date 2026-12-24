# amazon-science/storm-referring-multi-object-grounding

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/storm-referring-multi-object-grounding
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:09:54+00:00

## Project purpose

This repo provides the STORM-Bench data for **STORM: End-to-End Referring Multi-Object Tracking in Videos**.

## Why this project is used

This repo provides the STORM-Bench data for **STORM: End-to-End Referring Multi-Object Tracking in Videos**.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Quick Start: from pathlib import Path
- Quick Start: with open("storm-bench.json", "r", encoding="utf-8") as f:
- Quick Start: frame_root = Path("/path/to/your/frame_root")
- Quick Start: for clip_id, clip in data["clips"].items():
- Quick Start: frame_paths = [frame_root / rel_path for rel_path in clip["frames"]]
- Quick Start: for track_id, annotations in clip["tracks"].items():
- Quick Start: for ann in annotations:
- Quick Start: frame_path = frame_paths[ann["frame_idx"]]

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/storm-referring-multi-object-grounding/blob/main/README.md
- README SHA: 519b0c6cd09ac9aac61298b974dd185ca75e2351
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 6709bc545713441509db70805d93ea1aa0734563681e4a15e9f4a2ef1716b776

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
