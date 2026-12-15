# amazon-science/cdc-batch-rl

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/cdc-batch-rl
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-15T09:34:51+00:00

## Project purpose

Continuous Doubly Constrained Batch Reinforcement Learning ============================================= Reliant on too many experiments to learn good actions, current Reinforcement Learning (RL) algorithms have limited applicability in real-world settings, which can be too expensive to allow exploration. We propose an algorithm for batch RL, where effective policies are learned using only a fixed offline dataset instead of online interactions with the environment. The limited data in batch RL produces inherent uncertainty in value estimates of states/actions that were insufficiently represented in the training data. This leads to particularly severe extrapolation when our candidate policies diverge from one that generated the data. We propose to mitigate this issue via two straightforward penalties: a policy-constraint to reduce this divergence and a value-constraint that discourages ov

## Why this project is used

Code for Continuous Doubly Constrained Batch Reinforcement Learning, NeurIPS 2021.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py, algs/CDC/__init__.py, algs/CDC/cdc.py, misc/buffer.py

## Setup and usage

- Getting Started: python main.py --env_name halfcheetah-random-v0
- Getting Started: 'env_name' can be antmaze-umaze-v0, antmaze-umaze-diverse-v0, antmaze-medium-play-v0, antmaze-medium-diverse-v0,antmaze-large-play-v0,antmaze-large-diverse-v0, pen-human-v0,hammer-human-v0, door-human-v0,relocate-human-v0, pen-cloned-v0,hammer-cloned-v0, halfcheetah-random-v0,hopper-random-v0,walker2d-random-v0, door-cloned-v0, relocate-cloned-v0, 
- Getting Started: The code works on both GPU and CPU machines. Most of the hyperparameters are included in the main.py and ./misc/params_info.py. Also you can refer to the paper appendix for a complete list of hyperparameters.
- Getting Started: In order to run this code, you will need to install pytorch, gym, D4RL ,and MuJoCo. Please refer to Table S4 for more information.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/cdc-batch-rl/blob/main/README.md
- README SHA: 8a5de9bf6c145d7db9355807915a77b7fa2aa2f3
- Manifests: none
- Sampled source files: main.py, algs/CDC/__init__.py, algs/CDC/cdc.py, misc/buffer.py
- Git tree state: captured
- Evidence fingerprint: 2890c1de6427205ff47ebad25dedbf0d258036a2dbcb7f94fc71f16edcb435d1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
