# aws-samples/sample-dinov3-torchneuron-finetune

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-dinov3-torchneuron-finetune](https://github.com/aws-samples/sample-dinov3-torchneuron-finetune)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-dinov3-torchneuron-finetune/blob/main/README.md)
- README blob SHA: 49934e7d27264a51ed9359cd0f71787816ae9f5d
- README bytes captured: 27162
- README truncated at capture limit: False
- Repository ID: 1451998066
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:23:12+00:00

### Short excerpt (up to 300 words)

> NEURON_RT_VISIBLE_CORES=0 python -m dinoft.train An AWS account and **Checkpoints**: dinoft.predict loads model.pt

### README headings

- Fine-tune DINOv3 on AWS Trainium with plain PyTorch + TorchNeuron
- Contents
- 1. Prerequisites
- Cost estimate
- 2. Get a Trn2 instance
- 3. Connect and set up the environment
- or: aws ssm start-session --region $REGION --target <instance-id>   (then: sudo -iu ubuntu)
- 4. Clone the code and run the tests
- 5. Run fine-tuning
- 1 NeuronCore, compiled. About 2-4 minutes on a cold cache. Expect ~92.9 % test accuracy.
- Larger backbone (ViT-B/16, 86M params). Expect ~96.0 %.
- Other strategies
- Eager mode (no --compile): same results, about half the throughput
- bf16 autocast for the forward pass (fp32 master weights)
- Data parallel over all 4 logical NeuronCores (global batch 4 x 32 = 128)
- 6. Run inference tests
- [eval] acc <accuracy> on 3669 images | <N> images/s after warm-up | total <T>s
- samples/newfoundland_0.jpg: <breed> <probability>, <breed> <probability>, ...
- 7. Reproduce all the numbers (optional)
- 8. Clean up
- 9. Develop off Trainium
- Layout
- Flags
- Weights and licenses
- Citation
- Security
- Contributing
- Known limits (TorchNeuron public beta)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 1 NeuronCore, compiled. About 2-4 minutes on a cold cache. Expect ~92.9 % test accuracy.

> NEURON_RT_VISIBLE_CORES=0 python -m dinoft.train

### Technology and requirements: 1. Prerequisites

> An AWS account and

### Limitations and security: Security

> **Checkpoints**: dinoft.predict loads model.pt

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 36,098 |
| Shell | 10,665 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: datasets, pillow, pytest, timm, torch, torchvision

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-11-09T23:59:43Z
- Last pushed: 2026-11-09T23:59:37Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-dinov3-torchneuron-finetune)
- [README](https://github.com/aws-samples/sample-dinov3-torchneuron-finetune/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-dinov3-torchneuron-finetune/issues)
- [Releases](https://github.com/aws-samples/sample-dinov3-torchneuron-finetune/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
