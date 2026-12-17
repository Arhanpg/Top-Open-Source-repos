# siemens/policy_search_bb-alpha

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/policy_search_bb-alpha
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:50:14+00:00

## Project purpose

Python implementation of policy search and model training using $\alpha$-divergence minimization for Bayesian neural networks with latent variables. See:

## Why this project is used

Python implementation of policy search and model training using $\alpha$-divergence minimization for Bayesian neural networks with latent variables. See:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __init__.py, controller/__init__.py, controller/PolicySearch.py, environment/__init__.py

## Setup and usage

- Usage: 1. Insert industrialbenchmark_python in environment/:
- Usage: - Download python version of industrialbenchmark.
- Usage: - Move to environment/industrialbenchmark
- Usage: 2. Generate batch of state transitions:
- Usage: will generate a training and test set stored in environment/out
- Usage: X: Setpoint,A(t-14),..,A(t+1),R(t-15)..,R(t)
- Usage: python train_model.py 0.5
- Usage: Will train a BNN using bb-alpha with alpha=0.5

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/policy_search_bb-alpha/blob/master/README.md
- README SHA: 31a1e17421c30ee383fd385d67fbecdc317c8a4a
- Manifests: none
- Sampled source files: controller/PolicySearch.py
- Git tree state: captured
- Evidence fingerprint: e485c7422dfc4d4ab3c2d83a2f1b4b4bbc335d4b424135d718b7d00cf3b6a290

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
