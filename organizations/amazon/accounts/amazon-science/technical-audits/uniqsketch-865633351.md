# amazon-science/uniqsketch

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/uniqsketch
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:20:37+00:00

## Project purpose

**Sensitive, resource-efficient strain-level detection and abundance estimation in metagenomes.**

## Why this project is used

UniqSketch: sensitive and resource-efficient strain-level detection in metagenomes

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, CMake, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/comparesketch.cpp, src/querysketch.cpp, src/uniqsketch.cpp, include/ClusterUtil.hpp

## Setup and usage

- conda installation (recommended): conda install -c bioconda -c conda-forge uniqsketch
- Quick Start: UniqSketch consists of three utilities:
- Quick Start: * uniqsketch: build a signature index from a reference/target database
- Quick Start: * querysketch: query input read files against a constructed index
- Quick Start: * comparesketch: compute pairwise similarity between two sets of reference genomes
- Quick Start: 1. Construct a sketch index of size 81bp from three references and store it in sketch_index.tsv:
- Quick Start: uniqsketch --sensitive -k81 -o sketch_index.tsv ref_1.fa ref_2.fa ref_3.fa
- Quick Start: 2. Cluster nearly identical references and build a sketch from representatives only:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/uniqsketch/blob/main/README.md
- README SHA: 57657ad4dcc398b47936d190c954f26dcbdd0b60
- Manifests: CMakeLists.txt, Makefile
- Sampled source files: src/comparesketch.cpp, src/querysketch.cpp, src/uniqsketch.cpp, include/ClusterUtil.hpp
- Git tree state: captured
- Evidence fingerprint: 7ed412488c123cf2db20ec4ddfa5bddf9363baf219b3abf67baaa759e0a13385

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
