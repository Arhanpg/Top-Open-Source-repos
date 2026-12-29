# awslabs/awsome-distributed-ai

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/awsome-distributed-ai
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:43:25+00:00

## Project purpose

This repository contains reference architectures and examples for distributed AI training and inference on Amazon SageMaker HyperPod, AWS ParallelCluster, AWS Parallel Computing Service (AWS PCS), and Amazon Elastic Kubernetes Service (Amazon EKS). The examples cover different model families and sizes, training frameworks and parallel optimizations (PyTorch DDP/FSDP, Megatron-LM, NeMo), and serving engines (vLLM, SGLang, NVIDIA Dynamo).

## Why this project is used

Best practices, reference architectures, and examples for distributed AI training and inference on AWS.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Python, HCL, Dockerfile, Go, Makefile, Mustache, C
- Frameworks/libraries: Unknown / not established
- Dependency names: dask, huggingface_hub, hydra-core, img2dataset, numba, omegaconf, opencv-python-headless, pynvml, requests, tqdm, zstandard
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: architectures/sagemaker-hyperpod-eks/nvidia-cloud-functions/nvcf/sample-function/server.py, architectures/sagemaker-hyperpod-eks/slinky-slurm/lib/deploy_helpers.sh, validation/gpu-cluster-healthcheck/lib/aggregate-results.py, validation/gpu-cluster-healthcheck/lib/common.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/awsome-distributed-ai/blob/main/README.md
- README SHA: 28bfd4a832657e099cd489c6bceaac9782398bb6
- Manifests: ami/Makefile, micro-benchmarks/nccl-sendrecv/Makefile, observability/efa-node-exporter/Dockerfile, observability/efa-node-exporter/Makefile, examples/training/bionemo/requirements.txt, examples/training/ddp/Dockerfile
- Sampled source files: architectures/sagemaker-hyperpod-eks/nvidia-cloud-functions/nvcf/sample-function/server.py, architectures/sagemaker-hyperpod-eks/slinky-slurm/lib/deploy_helpers.sh, validation/gpu-cluster-healthcheck/lib/aggregate-results.py, validation/gpu-cluster-healthcheck/lib/common.sh
- Git tree state: captured
- Evidence fingerprint: b1ab21d1416e994ddc0d6de6a27dd5c2865a3582535db50aa8504cb96117dc40

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
