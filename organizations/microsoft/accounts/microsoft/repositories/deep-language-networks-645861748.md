# microsoft/deep-language-networks

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/deep-language-networks](https://github.com/microsoft/deep-language-networks)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/deep-language-networks/blob/main/README.md)
- README blob SHA: bef4f7472a4961bf20af537d6d2a122d610623a7
- README bytes captured: 13144
- README truncated at capture limit: False
- Repository ID: 645861748
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

We view Large Language Models as stochastic language layers in a network, where the learnable parameters are the natural language prompts at each layer. We stack two such layers, feeding the output of one layer to the next. We call the stacked architecture a Deep Language Network - DLN

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T08:10:55+00:00

### Short excerpt (up to 300 words)

> conda create -n dln conda create -n dln When it comes to

### README headings

- Deep Language Networks
- Abstract
- Setup
- Clone repo
- Installl dependencies
- Setup data
- Set your OpenAI API key
- Setup self-hosted models (vLLM)
- Datasets
- Get dataset sizes
- Get a batch
- Reset the split pointer
- Iterate over a dataset split
- Get all data from a split
- LLMs
- You can always provide extra keyword arguments to the `generate` method,
- which will override the ones provided when instantiating the models.
- Losses, Samplers and Scores
- array([1., 0., 1.], dtype=float32)
- LogProbs(logp_targets=array([-7.67090403]), distribution=array([-3.02606859]))
- Variational Inference experiments
- Limitations
- Citing Deep Language Networks
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installl dependencies

> conda create -n dln

### Technology and requirements: Installl dependencies

> conda create -n dln

### Limitations and security: Limitations

> When it comes to

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 252,173 |
| Shell | 50,119 |
| Dockerfile | 473 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: pytest, pytest-asyncio
- requirements.txt (capture: captured) — dependency clues: click, datasets, jinja2, numpy, openai, packaging, pytest, pytest-asyncio, pyyaml, requests, scipy, tenacity, tensorboard, termcolor, tiktoken, torch, transformers
- projects/demo/Dockerfile (capture: captured)
- projects/demo/requirements.txt (capture: captured) — dependency clues: altair, pandas, streamlit
- projects/guide/Dockerfile (capture: captured)
- projects/guide/requirements.txt (capture: captured) — dependency clues: streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 96
- Forks at capture: 13
- Last updated: 2026-10-19T09:25:32Z
- Last pushed: 2024-07-25T11:25:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/deep-language-networks)
- [README](https://github.com/microsoft/deep-language-networks/blob/main/README.md)
- [Issues](https://github.com/microsoft/deep-language-networks/issues)
- [Releases](https://github.com/microsoft/deep-language-networks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
