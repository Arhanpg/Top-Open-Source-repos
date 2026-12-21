# amazon-science/meta-q-learning

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/meta-q-learning
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T04:04:12+00:00

## Project purpose

Meta-Q-Learning ============================================= This paper introduces Meta-Q-Learning (MQL), a new off-policy algorithm for meta-Reinforcement Learning (meta-RL). MQL builds upon three simple ideas. First, we show that Q-learning is competitive with state-of-the-art meta-RL algorithms if given access to a context variable that is a representation of the past trajectory. Second, a multi-task objective to maximize the average reward across the training tasks is an effective method to meta-train RL policies. Third, past data from the meta-training replay buffer can be recycled to adapt the policy on a new task using off-policy updates. MQL draws upon ideas in propensity estimation to do so and thereby amplifies the amount of available data for adaptation. Experiments on standard continuous-control benchmarks suggest that MQL compares favorably with the state of the art in meta

## Why this project is used

Code for the paper "Meta-Q-Learning"( ICLR 2020)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Ruby, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py, rlkit/core/__init__.py, rlkit/core/serializable.py, algs/MQL/__init__.py

## Setup and usage

- Getting Started: python run_script.py --env cheetah-dir --gpu_id 0 --seed 0
- Getting Started: 'env' can be humanoid-dir, ant-dir, cheetah-vel, cheetah-dir, ant-goal, and walker-rand-params. The code works on GPU and CPU machine. For the experiments in this paper, we used p3.2xlarge. For complete list of hyperparameters, please refer to the paper appendix.
- Getting Started: In order to run this code, you will need to install Pytorch and MuJoCo. If you face any problem, please follow PEARL steps to install.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/meta-q-learning/blob/master/README.md
- README SHA: 883b151fbc0f30930873d5f6bb5b41574db74c09
- Manifests: rand_param_envs/mujoco_py/Gemfile
- Sampled source files: main.py, rlkit/core/__init__.py, rlkit/core/serializable.py, algs/MQL/__init__.py
- Git tree state: captured
- Evidence fingerprint: 3253239686f9ba43c93ea266ac2af22018d2a67fe404faf3c0e0e6210e3cba0b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
