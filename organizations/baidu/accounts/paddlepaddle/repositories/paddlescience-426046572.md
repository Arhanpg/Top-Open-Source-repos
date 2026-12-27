# PaddlePaddle/PaddleScience

- Company: Baidu
- GitHub account: [https://github.com/PaddlePaddle](https://github.com/PaddlePaddle)
- Mapping status: official-project-linked
- Repository: [PaddlePaddle/PaddleScience](https://github.com/PaddlePaddle/PaddleScience)
- Default branch: develop
- README: [Open upstream README](https://github.com/PaddlePaddle/PaddleScience/blob/develop/README.md)
- README blob SHA: fadfc38e97497620e9c404f24e2cfbb502632d09
- README bytes captured: 43558
- README truncated at capture limit: False
- Repository ID: 426046572
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

PaddleScience is SDK and library for developing AI-driven scientific computing applications based on PaddlePaddle.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T09:59:36+00:00

### Short excerpt (up to 300 words)

> *基于 PaddlePaddle 开发* 如果上述方式不可用，将仓库路径加入当前终端的 PYTHONPATH，再安装依赖。新开终端后，重新设置 PYTHONPATH： cd

### README headings

- 简介
- 核心特性
- 安装与快速开始
- 1. 创建 Python 3.12 环境
- 2. 安装 PaddlePaddle
- 3. 安装 PaddleScience
- 如果 GitHub 访问较慢，使用 Gitee 镜像
- git clone -b develop https://gitee.com/paddlepaddle/PaddleScience.git
- 稳定版
- 每日构建版（nightly build）
- uv pip install https://paddle-qa.bj.bcebos.com/PaddleScience/whl/latest/dist/paddlesci-0.0.0-py3-none-any.whl --default-index https://pypi.tuna.tsinghua.edu.cn/simple
- $env:PYTHONPATH="$env:PYTHONPATH;$PWD"    # Windows PowerShell
- 4. 验证安装与运行示例
- 验证基础功能
- 运行快速开始示例（需源码目录）
- 最近更新
- 案例列表
- 生态工具
- 支持与建议
- 致谢
- 合作单位
- 开源协议

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> *基于 PaddlePaddle 开发*

### Getting started and usage: uv pip install https://paddle-qa.bj.bcebos.com/PaddleScience/whl/latest/dist/paddlesci-0.0.0-py3-none-any.whl --default-index https://pypi.tuna.tsinghua.edu.cn/simple

> 如果上述方式不可用，将仓库路径加入当前终端的 PYTHONPATH，再安装依赖。新开终端后，重新设置 PYTHONPATH： cd

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 6,715,850 |
| Jupyter Notebook | 456,501 |
| Cuda | 64,420 |
| Shell | 35,672 |
| C | 20,108 |
| Dockerfile | 3,837 |
| Cython | 3,099 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: colorlog, einops, h5py, hydra-core, imageio, matplotlib, meshio, numpy, psutil, pydantic, pyevtk, pyyaml, requests, scikit-learn, scikit-optimize, scipy, seaborn, sympy, tqdm, typing-extensions
- docker/Dockerfile (capture: captured)
- docs/requirements.txt (capture: captured) — dependency clues: Jinja2, matplotlib, mike, mkdocs, mkdocs-autorefs, mkdocs-git-revision-date-localized-plugin, mkdocs-glightbox, mkdocs-include-markdown-plugin, mkdocs-material, mkdocs-material-extensions, mkdocs-static-i18n, mkdocs-video, mkdocstrings, mkdocstrings-python, numpy, pymdown-extensions, pyyaml, scipy, sympy, zensical
- examples/amgnet/requirements.txt (capture: captured) — dependency clues: matplotlib, pyamg, scipy
- examples/aurora/requirements.txt (capture: captured) — dependency clues: netCDF4, numcodecs, xarray

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 455
- Forks at capture: 249
- Last updated: 2026-12-26T04:08:40Z
- Last pushed: 2026-12-26T03:40:46Z
- Topics: ai4science, deep-learning, machine-learning, operator-learning, paddlepaddle, self-supervised-learning, supervised-learning

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/PaddlePaddle/PaddleScience)
- [README](https://github.com/PaddlePaddle/PaddleScience/blob/develop/README.md)
- [Issues](https://github.com/PaddlePaddle/PaddleScience/issues)
- [Releases](https://github.com/PaddlePaddle/PaddleScience/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
