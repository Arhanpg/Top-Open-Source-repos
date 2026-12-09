# microsoft/Addressing-signal-delay-in-deep-RL

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Addressing-signal-delay-in-deep-RL
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:47:07+00:00

## Project purpose

**🔥 ICLR 2024 (Spotlight)**

## Why this project is used

Addressing Signal Delay in Deep Reinforcement Learning

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/entry.py, src/tianshou/mujoco_env.py, src/tianshou/policy.py, utils/__init__.py

## Setup and usage

- Quick Start: Use the following command to start a simple run:
- Quick Start: python src/entry.py \

## Limitations and caveats

- **Limitations**: These algorithms were developed in a simulated environment and have not been tested for use in real robots. Algorithms may work less effectively when there is an extremely long delay (> 25 steps in MuJoCo, which corresponds to several seconds).

## Evidence and provenance

- README: https://github.com/microsoft/Addressing-signal-delay-in-deep-RL/blob/main/README.md
- README SHA: ac59b87601a86cd0688bfa18eb1298dd54a6bb5c
- Manifests: .devcontainer/Dockerfile
- Sampled source files: src/entry.py, src/tianshou/mujoco_env.py, src/tianshou/policy.py, utils/__init__.py
- Git tree state: captured
- Evidence fingerprint: 60bed980ebbe692a9d807b1775cbb8ac8f4e7d4d117353566f1dca45ed673602

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
