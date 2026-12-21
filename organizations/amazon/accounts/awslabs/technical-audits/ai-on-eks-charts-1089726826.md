# awslabs/ai-on-eks-charts

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/ai-on-eks-charts
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T03:58:20+00:00

## Project purpose

A comprehensive collection of Helm charts for deploying AI workloads on Amazon Elastic Kubernetes Service (EKS). This repository provides configurations for various AI models including large language models (LLMs), diffusion models, and other machine learning inference services.

## Why this project is used

A comprehensive collection of Helm charts for deploying AI workloads on Amazon Elastic Kubernetes Service (EKS). This repository provides configurations for various AI models including large language models (LLMs), diffusion models, and other machine learning inference services.

## Core features

- **Multiple Inference Engines**: Support for vLLM, SGLang, Ray, Triton, and Diffusers: **Multiple Inference Engines**: Support for vLLM, SGLang, Ray, Triton, and Diffusers
  - Evidence: README.md#Features
- **Model Variety**: Pre-configured charts for popular models including:: **Model Variety**: Pre-configured charts for popular models including:
  - Evidence: README.md#Features
- Llama 2/3/3.1/3.2 series: Llama 2/3/3.1/3.2 series
  - Evidence: README.md#Features
- DeepSeek R1 Distill: DeepSeek R1 Distill
  - Evidence: README.md#Features
- Mistral models: Mistral models
  - Evidence: README.md#Features
- Stable Diffusion variants: Stable Diffusion variants
  - Evidence: README.md#Features
- Flux and other diffusion models: Flux and other diffusion models
  - Evidence: README.md#Features
- **Scalability**: Auto-scaling configurations and distributed inference support: **Scalability**: Auto-scaling configurations and distributed inference support
  - Evidence: README.md#Features
- **Hardware Optimization**: GPU and AWS Neuron support: **Hardware Optimization**: GPU and AWS Neuron support
  - Evidence: README.md#Features
- **Batteries Included**: Includes monitoring, logging, and best practices: **Batteries Included**: Includes monitoring, logging, and best practices
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, Go Template, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: charts/inference-charts/files/hf_s3_sync.py

## Setup and usage

- Quick Start: 0. For gated models only, create a Hugging Face Token and store it in a Kubernetes secret (replace your_huggingface_token with the actual token). Public models do not require this secret.
- Quick Start: kubectl create secret generic hf-token --from-literal=token=your_huggingface_token
- Quick Start: 1. Add the Helm repository:
- Quick Start: helm repo add ai-on-eks https://awslabs.github.io/ai-on-eks-charts/
- Quick Start: 2. Install a model (example with Qwen 3 1.7B):
- Quick Start: helm install qwen3-1-7b ai-on-eks/inference-charts \
- Quick Start: -f https://raw.githubusercontent.com/awslabs/ai-on-eks-charts/refs/heads/main/charts/inference-charts/values-qwen3-1.7b-vllm.yaml

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/ai-on-eks-charts/blob/main/README.md
- README SHA: fcec8314736d755c0873fdbf334c10246710a7a8
- Manifests: charts/inference-charts/docker/qwen3-vllm-neuron/Dockerfile
- Sampled source files: charts/inference-charts/files/hf_s3_sync.py
- Git tree state: captured
- Evidence fingerprint: c1f14789d1457209eed730397f91f36ee0a41f8814cc4a53d19304cb8d08e301

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
