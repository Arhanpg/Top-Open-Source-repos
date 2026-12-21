# aws-samples/amazon-braket-community-detection

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-braket-community-detection
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T04:04:36+00:00

## Project purpose

This code package is for solving network community detection problems using hybrid quantum annealing on Amazon Braket. To learn more background information, you can read our AWS quantum blog post series on community detection Part 1 and Part 2.

## Why this project is used

Community detection in complex networks using hybrid quantum annealing on Amazon Braket

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-braket-ocean-plugin, amazon-braket-sdk, dwave-ocean-sdk, matplotlib, minorminer, networkx, pandas, scipy
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/graph_community.py, src/hybrid_job_community_detection.py, src/qbsolv_community.py, src/qubo_community.py

## Setup and usage

- Quick Start: The tutorial notebook Notebook_QBSolv_community_detection provides a step-by-step guide on how to formulate community detection as a Quadratic Unconstrained Binary Optimization (QUBO) problem, similar to the work done by Negre et. al. We then demonstrate how to use the open source QBSolv library, which provides quantum-classical hybrid solvers for 
- Quick Start: **Table of Contents for the Tutorial Notebook**
- Quick Start: * Modularity-based community detection
- Quick Start: * Community detection as a QUBO problem
- Quick Start: * List of key functions for community detection
- Quick Start: * Download graph data
- Quick Start: * Prepare graph data for community detection
- Quick Start: * Apply QBSolv for community detection

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-braket-community-detection/blob/main/README.md
- README SHA: 801ff223d66053e8a5cbf8782998c7b3c40441fc
- Manifests: requirements.txt
- Sampled source files: src/graph_community.py, src/hybrid_job_community_detection.py, src/qbsolv_community.py, src/qubo_community.py
- Git tree state: captured
- Evidence fingerprint: 7654f2164902cd62ef9fb0129b7ed5f924ff913a6df2d1a9e16110131de82c0c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
