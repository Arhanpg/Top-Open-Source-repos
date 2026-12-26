# microsoft/BlockOptimizers

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BlockOptimizers
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:17:22+00:00

## Project purpose

This repository implements

## Why this project is used

This repository implements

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

Architecture is not interpreted in evidence-only mode. Sampled source files: block_optim.py

## Setup and usage

- Usage: Both implementations of BAdam and BREAD are based on on the class BlockOptimizer, which wraps the original optimizer (e.g. torch.optim.AdamW) to change its behavior, such as using block-wise update, injecting on-the-fly SGD hook, and dynamically adjusting trainable parameters.
- Usage: To start with, one shall copy the block_optim.py into local directory and add the following modification on the original code.
- Usage: from block_optim import BlockOptimizer
- Usage: optimizer = BlockOptimizer(
- Usage: base_optimizer=original_optimizer, # can be any torch.Optimizer
- Usage: named_parameters_list=list(model.named_parameters()),
- Usage: switch_block_every=100, # optimize each block sub-problem by 100 steps
- Usage: switch_mode="random", # update order of blocks, one can choose "random" (random reshuffling update order), "ascending" (update from input layer to output layer), or "descending" (update from output layer to input layer). The default is "random".

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/BlockOptimizers/blob/main/README.md
- README SHA: e5b00b439598dc2b33d918795878a168120b1bef
- Manifests: none
- Sampled source files: block_optim.py
- Git tree state: captured
- Evidence fingerprint: 919f7b960e1dadb6395793ecf1e66886487cad5f66e90fc7b2334edebbdd9867

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
