---
repository: meta-pytorch/torchtune
url: https://github.com/meta-pytorch/torchtune
category: ai-machine-learning
subcategory: llm-fine-tuning
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README maintenance statement, pyproject.toml, LICENSE and recipe layout inspected
---

# meta-pytorch/torchtune

**GitHub:** [https://github.com/meta-pytorch/torchtune](https://github.com/meta-pytorch/torchtune)  
**Category:** AI and machine learning / LLM fine-tuning  
**Default branch:** `main`  
**Audit status:** Manual static review of project capabilities, package dependencies, recipes and license. No recipe was installed or executed.

## Technology stack

- **Language/runtime:** Python 3.9+.
- **Framework:** PyTorch-native post-training library.
- **Data/model integrations:** TorchData, Hugging Face Datasets/Hub, Safetensors, Kaggle Hub, SentencePiece, Tiktoken, Blobfile and Tokenizers.
- **Training configuration:** YAML recipes and OmegaConf.
- **Optimization/runtime:** NumPy, tqdm, psutil; optional distributed/RL components include TorchRL, TensorDict, Ray and vLLM.
- **CLI:** `tune` command entry point.
- **License:** BSD 3-Clause.

## Core features

- Provides configurable recipes for supervised fine-tuning, knowledge distillation, DPO, PPO, GRPO and quantization-aware training.
- Supports full fine-tuning and LoRA/QLoRA workflows for supported recipes.
- Includes readable PyTorch implementations of model architectures such as Llama, Gemma, Mistral, Phi and Qwen.
- Uses YAML configurations for training, evaluation, quantization and inference.
- Includes multi-device and multi-node recipe support for selected methods and model families.
- Publishes example memory/throughput measurements and optimization guidance in its documentation.

## Why and how it is useful

Torchtune was designed as a hackable, PyTorch-native post-training toolkit for researchers who want readable recipes and control over LLM fine-tuning. Its model implementations and recipe configurations can still be useful as reference material or in a maintained fork.

## Evidence and verification status

- [Upstream README](https://github.com/meta-pytorch/torchtune/blob/main/README.md)
- [Package metadata](https://github.com/meta-pytorch/torchtune/blob/main/pyproject.toml)
- [LICENSE](https://github.com/meta-pytorch/torchtune/blob/main/LICENSE)
- Verified: package runtime/dependencies, recipe families, selected model coverage and BSD 3-Clause license.
- **Critical maintenance status:** The current README explicitly states that torchtune is no longer actively maintained and that development wound down in 2025. This is the repository's own maintenance notice, not an inference from commit frequency.
- **Adoption recommendation:** Treat the code as a reference or fork candidate, not as a default choice for a new production fine-tuning stack unless a team assumes maintenance responsibility and validates compatibility with its current PyTorch/runtime versions.
- **Benchmark caveat:** README memory/throughput figures are project-published measurements under specified hardware/configurations; they were not reproduced in this audit.
- Not verified: current compatibility with recent model releases, installation, distributed training, recipe correctness or security.
