# Azure/optimized-pytorch-on-databricks-and-fabric

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/optimized-pytorch-on-databricks-and-fabric](https://github.com/Azure/optimized-pytorch-on-databricks-and-fabric)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/optimized-pytorch-on-databricks-and-fabric/blob/main/README.md)
- README blob SHA: 7871121c36f773397f6ba22cda21c6e4125f248b
- README bytes captured: 7085
- README truncated at capture limit: False
- Repository ID: 652688677
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample code for running optimized training of Hugging Face models with PyTorch FSDP on Azure Databricks and optimized inference with BetterTransformer on MIcrosoft Fabric

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T15:08:11+00:00

### Short excerpt (up to 300 words)

> No README excerpt captured. Use the upstream README link.

### README headings

- PyTorch model training with *Fully Sharded Data Parallel* on Azure Databricks and inference with *BetterTransformer* on Microsoft Fabric
- This is the repository for the blog post [Training and Inference of LLMs with PyTorch Fully Sharded Data Parallel and Better Transformer](https://techcommunity.microsoft.com/t5/ai-customer-engineering-team/training-and-inference-of-llms-with-pytorch-fully-sharded-data/ba-p/3845995)
- This repository contains sample code showing how to perform optimized model training with PyTorch [Fully Sharded Data Parallel]( https://pytorch.org/tutorials/intermediate/FSDP_tutorial.html#getting-started-with-fully-sharded-data-parallel-fsdp) training, and how to perform optimized model inference using PyTorch [BetterTransformer]( https://pytorch.org/blog/a-better-transformer-for-fast-transformer-encoder-inference/) through an [integration with Hugging Face Optimum](https://huggingface.co/docs/optimum/bettertransformer/tutorials/convert).
- Data preparation and model inference are performed on [Microsoft Fabric]( https://learn.microsoft.com/en-us/fabric/get-started/microsoft-fabric-overview). Model training is performed on [Azure Databricks]( https://learn.microsoft.com/en-us/azure/databricks/introduction/).
- To reproduce the notebooks, you will need to setup the following infrastructure:
- The notebooks provided here are the following and should be run in the following order:
- After running the notebooks, if running on the same configuration as described above, you should see a 3.5X improvement in model training time, on GPU, and a 6X improvement in model inference time, on CPU.
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

No selected README section excerpts were captured.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 440,498 |
| Shell | 170 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 7
- Forks at capture: 9
- Last updated: 2026-07-15T13:04:39Z
- Last pushed: 2023-06-15T15:03:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/optimized-pytorch-on-databricks-and-fabric)
- [README](https://github.com/Azure/optimized-pytorch-on-databricks-and-fabric/blob/main/README.md)
- [Issues](https://github.com/Azure/optimized-pytorch-on-databricks-and-fabric/issues)
- [Releases](https://github.com/Azure/optimized-pytorch-on-databricks-and-fabric/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
