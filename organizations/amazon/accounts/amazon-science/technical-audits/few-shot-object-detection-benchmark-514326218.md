# amazon-science/few-shot-object-detection-benchmark

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/few-shot-object-detection-benchmark
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:58:21+00:00

## Project purpose

This is the PyTorch implementation of Our ECCV paper. It proposes a benchmark for multi-domain few-shot object detection.

## Why this project is used

This is the PyTorch implementation of Our ECCV paper. It proposes a benchmark for multi-domain few-shot object detection.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: lxml, pandas, pycocotools, sklearn, xml
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: common/openimages_dataset.py, datasets/clipart/conversion.py, datasets/clipart/pascal_voc_io.py, datasets/crowdhuman/conversion.py

## Setup and usage

- Installation: In this repo, we mainly provide the scripts needed to run MoFSOD benchmarks on top of several few-shot/general detection methods.
- Installation: To run baselines in the paper, you need to checkout these repos:
- Installation: Please follow each repo's instructions to install.
- Installation: All of the above codebasese are based on Detectron2.
- Installation: Due to compatibility issues, we use Detectron2-v0.3 for FSCE and FsDet,
- Installation: and Detectron2-v0.5 for DeFRCN, UniDet and Detic. Our suggestions is to build two docker images, one with Detectron2-v0.3 and the other with
- Installation: Detectron2-v0.5 and use separate dockers for different experiments.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/few-shot-object-detection-benchmark/blob/main/README.md
- README SHA: 8be6a6cd3acf36e205fb1f6a3ba1dd2a1aafe09f
- Manifests: requirements.txt
- Sampled source files: common/openimages_dataset.py, datasets/clipart/conversion.py, datasets/clipart/pascal_voc_io.py, datasets/crowdhuman/conversion.py
- Git tree state: captured
- Evidence fingerprint: 9332da2146bd5053d5b9c3454aa83ae0ba99af197da8f098272b908946e5759b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
