# aws-samples/fine-tune-qwen2-vl-with-llama-factory

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/fine-tune-qwen2-vl-with-llama-factory](https://github.com/aws-samples/fine-tune-qwen2-vl-with-llama-factory)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/fine-tune-qwen2-vl-with-llama-factory/blob/main/README.md)
- README blob SHA: f6b9f4c660c365982d920b6cdf83b61098f17c1c
- README bytes captured: 10007
- README truncated at capture limit: False
- Repository ID: 873954007
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T01:58:40+00:00

### Short excerpt (up to 300 words)

> wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh chmod +x See CONTRIBUTING for more

### README headings

- Finetune Qwen2-VL-7B wtih LLaMA Factory
- Solution Architecture
- Cluster Creation
- Lifecycle Scripts
- Cluster Configuration
- Scaling the Cluster
- Shutting Down the Cluster
- Notes
- Cluster connection
- SSH into controller node
- Connect with VSCode on local machine
- Training and evaluation
- Miniconda install
- Create environment on worker node (i.e. g5.2xlarge)
- If you are finetuning Qwen2.5 VL, you might need to use transformers>4.49.0
- see issue: https://github.com/huggingface/transformers/pull/36188
- pip install git+https://github.com/huggingface/transformers@v4.49.0-SmolVLM-2
- or
- pip install git+https://github.com/huggingface/transformers@v4.49.0-SigLIP-2
- Start the data pre-processing
- Prepare PiSSA Qwen2-VL Model
- Start the training job
- Supervised Fine-Tuning on Single Node
- Supervised Fine-Tuning on Multiple Nodes
- Export Models with merge LoRA
- Evaluation
- Step 1. Inference
- Step 2. Scoring
- Hosting
- [Optional] Quantization with AutoAWQ

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Miniconda install

> wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh chmod +x

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 1,738,936 |
| Python | 47,929 |
| Shell | 2,506 |
| Dockerfile | 154 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- hosting_vllm/updated-vllm-0.9.0-sagemaker-endpoint/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 35
- Forks at capture: 6
- Last updated: 2026-07-08T15:17:03Z
- Last pushed: 2025-07-02T06:51:50Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/fine-tune-qwen2-vl-with-llama-factory)
- [README](https://github.com/aws-samples/fine-tune-qwen2-vl-with-llama-factory/blob/main/README.md)
- [Issues](https://github.com/aws-samples/fine-tune-qwen2-vl-with-llama-factory/issues)
- [Releases](https://github.com/aws-samples/fine-tune-qwen2-vl-with-llama-factory/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
