# amazon-science/replay-based-recurrent-rl

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/replay-based-recurrent-rl
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:33:57+00:00

## Project purpose

Official codebase for the paper Task-Agnostic Continual Reinforcement Learning: Gaining Insights and Overcoming Challenges. The code can be useful to run continual RL (or multi-task RL) experiments in Meta-World (e.g. in Continual-World) as well as large-scale study in the synthetic benchmark Quadratic Optimization. The baselines, including replay-based recurrent RL (3RL) and ER-TX, are modular enough to be ported into another codebase as well.

## Why this project is used

Code for "Task-Agnostic Continual RL: In Praise of a Simple Baseline"

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: pyyaml, seaborn
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: code/main.py, code/algs/SAC/__init__.py, code/algs/SAC/sac.py, code/misc/__init__.py

## Setup and usage

- Installation: Essentially what you need is
- Installation: It can be quite tricky to install mujoco_py, as well as running Meta-World.
- Installation: For this reason, we've used Sequoia to create the continual reinforcement learning environments.
- Installation: Here's how you can install the dependencies in MacOS (BigSur)
- Installation: 1. create a env, ideally w/ conda
- Installation: conda create -n tacrl python=3.8
- Installation: 2. install Sequoia w/ Meta-World add-on
- Installation: pip install "sequoia[metaworld] @ git+https://www.github.com/lebrice/Sequoia.git@pass_seed_to_metaworld_envs"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/replay-based-recurrent-rl/blob/main/README.md
- README SHA: b4d18e8de390c058b8c2d4414b5c37fbcacb121e
- Manifests: requirements.txt
- Sampled source files: code/main.py, code/algs/SAC/__init__.py, code/algs/SAC/sac.py, code/misc/__init__.py
- Git tree state: captured
- Evidence fingerprint: 2e359cf297b089362a61a7d9849c99e170d81f82c4b02f8e10d278c0fb275b72

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
