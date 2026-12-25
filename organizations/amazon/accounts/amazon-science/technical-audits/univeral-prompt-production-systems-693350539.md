# amazon-science/univeral-prompt-production-systems

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/univeral-prompt-production-systems
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:23:33+00:00

## Project purpose

The source code uses the huggingface implementation of transformers adapted for multitask training. The code in this repo replicates results of the paper On Conditional and Compositional Language Model Differentiable Prompting. Our paper was accepted at IJCAI 2023 (https://arxiv.org/abs/2307.01446).

## Why this project is used

The source code uses the huggingface implementation of transformers adapted for multitask training. The code in this repo replicates results of the paper On Conditional and Compositional Language Model Differentiable Prompting. Our paper was accepted at IJCAI 2023 (https://arxiv.org/abs/2307.01446).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: comet_ml, datasets, pytorch-lightning, pyyaml, scikit-learn, swifter, torch, torchsort, torchvision, tqdm, transformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/multi_task_data/__init__.py, src/multi_task_data/data_args.py, src/multi_task_data/lightning_data_wrapper.py

## Setup and usage

- Usage: usage: run.py [-h] --model_name_or_path MODEL_NAME_OR_PATH
- Usage: [--model_variation MODEL_VARIATION] [--config_name CONFIG_NAME]
- Usage: [--tokenizer_name TOKENIZER_NAME]
- Usage: [--length_penalty LENGTH_PENALTY] [--num_beams NUM_BEAMS]
- Usage: [--cache_dir CACHE_DIR]
- Usage: [--freeze_encoder_layers FREEZE_ENCODER_LAYERS]
- Usage: [--freeze_decoder_layers FREEZE_DECODER_LAYERS]
- Usage: [--unfreeze_up_proj [UNFREEZE_UP_PROJ]]

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/univeral-prompt-production-systems/blob/main/README.md
- README SHA: 5d5e4c9060d7348c3dbbe8fbdbf546c4d144e8a0
- Manifests: requirements.txt
- Sampled source files: src/multi_task_data/data_args.py, src/multi_task_data/lightning_data_wrapper.py
- Git tree state: captured
- Evidence fingerprint: 91450008116edb642497b0767ee669bbe90fb65428046d8a35f7aa88bf925938

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
