# aws-samples/sample-dreamzero-finetuning-on-sagemaker

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-dreamzero-finetuning-on-sagemaker](https://github.com/aws-samples/sample-dreamzero-finetuning-on-sagemaker)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-dreamzero-finetuning-on-sagemaker/blob/main/README.md)
- README blob SHA: 158cc2f31c190c5081c30254a1e644e93db3bcab
- README bytes captured: 53380
- README truncated at capture limit: False
- Repository ID: 1349793917
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Fine-tune NVIDIA's DreamZero (14B World Action Model) on your own robot dataset with one command, on Amazon SageMaker

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:32:24+00:00

### Short excerpt (up to 300 words)

> Three commands, on the An AWS account with **Infrastructure.** The CDK stack

### README headings

- Fine-tune DreamZero (World Action Model) on Amazon SageMaker
- What a first run costs and how long it takes
- What's here
- Prerequisites
- Quick start
- 1. Infrastructure, once per region. Also kicks off the training-image build
- in CodeBuild (~15 min plus queueing), in the background — the deploy returns.
- 2. Python deps, the pinned DreamZero clone, wait for the image build, write
- pipeline/pipeline_config.json, stage the base weights to S3 (one-time).
- 3. Fetch + validate + prep the dataset, smoke gate, full run, merge.
- Configuration: three files, three jobs
- Bring your own dataset
- If your dataset is LeRobot v3
- 1. Many repos still tag the v2.1 tree — try this before writing anything
- 2. Otherwise convert locally (no AWS needed), then point the pipeline at it
- Datasets that are already GEAR-prepped
- Validation runs before any compute
- Holding out episodes for a real generalization number
- Five ways to silently train a broken model
- Running one stage at a time
- The smoke test alone
- local stages + the smoke job, then stop
- the smoke job only, against a corpus already staged under this --name
- The training job alone
- The merge job alone
- If a training job is interrupted
- Dry-run any of them first
- The merge: the one step you must not skip
- Confirm it actually happened
- empty output = not merged

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> Three commands, on the

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> **Infrastructure.** The CDK stack

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 234,834 |
| Shell | 29,441 |
| Dockerfile | 6,200 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, cdk-nag, constructs
- docker/Dockerfile (capture: captured)
- pipeline/requirements.txt (capture: captured) — dependency clues: boto3, hf_transfer, huggingface_hub, imageio-ffmpeg, numpy, pandas, pyarrow, pyyaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-09-11T14:28:21Z
- Last pushed: 2026-09-09T11:25:51Z
- Topics: aws-cdk, fine-tuning, generative-ai, lerobot, lora, machine-learning, robotics, sagemaker, world-model

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-dreamzero-finetuning-on-sagemaker)
- [README](https://github.com/aws-samples/sample-dreamzero-finetuning-on-sagemaker/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-dreamzero-finetuning-on-sagemaker/issues)
- [Releases](https://github.com/aws-samples/sample-dreamzero-finetuning-on-sagemaker/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
