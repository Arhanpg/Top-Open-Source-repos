# aws-samples/sample-eks-inference-benchmarking-tool

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-inference-benchmarking-tool](https://github.com/aws-samples/sample-eks-inference-benchmarking-tool)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-inference-benchmarking-tool/blob/main/README.md)
- README blob SHA: 11adea88249b40eef85acad05696c950a9584e12
- README bytes captured: 10402
- README truncated at capture limit: False
- Repository ID: 1357332733
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Well-lit paths for real-time LLM inference on Amazon EC2/EKS: tested recipes for optimizations we’ve already benchmarked, plus homegrown and off-the-shelf tools (NVIDIA Model Optimizer, MLPerf LoadGen, AIPerf) so you can run your own benchmark tests.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:04:01+00:00

### Short excerpt (up to 300 words)

> python3 -m pip install Install Python 3.10+ Create See CONTRIBUTING for more

### README headings

- eks-inference-benchmarking-tool
- Core capabilities
- Prerequisites
- Quickstart
- 1. Install the local benchmark client
- 1. Clone this repository
- 2. Set up a virtual environment
- 3. Install the CLI
- 4. Verify the installation
- 2. Build the quantizer image (only for recipes that quantize locally)
- 3. Follow the selected runbook
- Quantization
- vLLM recipes
- NCCL experiments
- Profile GPUs with Nsight Systems
- Reference
- FAQs
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 3. Install the CLI

> python3 -m pip install

### Technology and requirements: Prerequisites

> Install Python 3.10+ Create

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 669,026 |
| Shell | 128,209 |
| Dockerfile | 6,267 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: PyYAML, aiohttp, aiperf, click, jinja2, mlcommons-loadgen, rich, tiktoken, transformers
- app/bench/Dockerfile (capture: captured)
- app/bench/requirements.txt (capture: captured) — dependency clues: aiohttp
- app/quantize/Dockerfile (capture: captured)
- app/quantize/requirements.txt (capture: captured) — dependency clues: accelerate, nvidia-modelopt, transformers
- app/vllm-efa/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-12-05T15:03:42Z
- Last pushed: 2026-12-05T07:44:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-inference-benchmarking-tool)
- [README](https://github.com/aws-samples/sample-eks-inference-benchmarking-tool/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-inference-benchmarking-tool/issues)
- [Releases](https://github.com/aws-samples/sample-eks-inference-benchmarking-tool/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
