---
repository: jwohlwend/boltz
url: https://github.com/jwohlwend/boltz
category: research-scientific-computing
subcategory: computational-biology
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T1 / E1 / Research prototype.
---

# jwohlwend/boltz

**GitHub:** [https://github.com/jwohlwend/boltz](https://github.com/jwohlwend/boltz)  
**Category:** research-scientific-computing / computational-biology  
**Source-report category:** 19. Research and Scientific Computing  
**Stars in report (2026-12-02):** 4,400  
**License in report:** MIT (both code AND weights)  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Fully MIT-licensed biomolecular foundation model family (Boltz-1 / Boltz-2) jointly predicting 3D biomolecular complex structures and ligand binding affinities (affinity_probability_binary and log10(IC50))—which the authors report approaches physics-based free-energy perturbation (FEP) accuracy while running 1,000× faster (evaluation scripts remain pending).

## Why it is useful

Unlike AlphaFold3's restrictive non-commercial terms, Boltz releases both code and model weights under MIT, permitting commercial early-stage drug screening and hit-to-lead optimization.

## Core features

Joint structure + binding-affinity prediction; contact, method, and template conditioning; covalent/noncanonical modification handling; NVIDIA cuEquivariance GPU kernel acceleration; YAML batch inference with optional authenticated MSA server; embedding dumps; community Tenstorrent port.

## Technology stack

Python (pyproject.toml), PyTorch, CUDA / NVIDIA cuEquivariance, mmCIF/PDB output pipelines.

## Architecture

Pairformer + diffusion structure-prediction backbone extended in Boltz-2 with dual affinity heads (hit-discovery binder classifier + lead-optimization IC50 regressor).

## Installation and quick start

pip install boltz[cuda] -U (omit [cuda] for CPU), then boltz predict input.yaml --use_msa_server.

## Practical use cases and integration

Academic structural biology, commercial biotech virtual screening, and in-silico ligand optimization pipelines.

## Community and trend evidence

4.4k stars, 930 forks, dozens of external contributors across v1.0→v2.0.1 releases.

## License and security

Pure MIT License covering both code and weights (explicit commercial permission); supports authenticated MSA server credentials.

## Limitations and risks

Boltz-2 updated evaluation scripts and retraining code are still marked "Coming soon" (training currently documented for Boltz-1 only); CPU inference is significantly slower than CUDA GPU execution.

## Engineering value score

9.12 / 10 (Usefulness: 9.4 | Popularity: P3 (C:8.5) | Trend: T1 (A:9.0) — U:9.4 P:8.8 I:9.9 Q:8.8 D:8.8 C:8.5 A:9.0 N:9.8 G:8.4 R:9.8).

## Evidence and audit status

Directly browsed GitHub repo and releases (github. com/jwohlwend/boltz). README, MIT code/weight terms, release history, and pending Boltz-2 training/eval gaps verified; raw pyproject.toml and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
