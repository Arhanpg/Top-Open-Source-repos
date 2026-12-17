# amazon-science/crossnorm-selfnorm

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/crossnorm-selfnorm
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:55:29+00:00

## Project purpose

This is the official PyTorch implementation of our CNSN paper, in which we propose CrossNorm (CN) and SelfNorm (SN), two simple, effective, and complementary normalization techniques to improve generalization robustness under distribution shifts. @article{tang2021cnsn, title={CrossNorm and SelfNorm for Generalization under Distribution Shifts}, author={Zhiqiang Tang, Yunhe Gao, Yi Zhu, Zhi Zhang, Mu Li, Dimitris Metaxas}, journal={arXiv preprint arXiv:2102.02811}, year={2021} }

## Why this project is used

CrossNorm and SelfNorm for Generalization under Distribution Shifts, ICCV 2021

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: augmentations.py, cifar.py, cifar10-scripts/allconv/run-cn.sh, cifar10-scripts/allconv/run-cnsn-augmix.sh

## Setup and usage

- Usage: We have included sample scripts in cifar10-scripts, cifar100-scripts, and imagenet-scripts.
- Usage: For example, there are 5 scripts for CIFAR-100 and WideResNet:
- Usage: 1. ./cifar100-scripts/wideresnet/run-cn.sh
- Usage: 2. ./cifar100-scripts/wideresnet/run-sn.sh
- Usage: 3. ./cifar100-scripts/wideresnet/run-cnsn.sh
- Usage: 4. ./cifar100-scripts/wideresnet/run-cnsn-consist.sh (Use CNSN with JSD consistency regularization)
- Usage: 5. ./cifar100-scripts/wideresnet/run-cnsn-augmix.sh (Use CNSN with AugMix)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/crossnorm-selfnorm/blob/main/README.md
- README SHA: baabd8b5e3dd0f579df0bdf9965282808514eee3
- Manifests: none
- Sampled source files: augmentations.py, cifar.py, cifar10-scripts/allconv/run-cn.sh, cifar10-scripts/allconv/run-cnsn-augmix.sh
- Git tree state: captured
- Evidence fingerprint: c6268512384b9fb183e1768acf1e12b7959445e889cf76548f98693d7a091dc9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
