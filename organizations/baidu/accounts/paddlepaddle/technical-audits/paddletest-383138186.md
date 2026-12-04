# PaddlePaddle/PaddleTest

- Company: Baidu
- Account: PaddlePaddle
- Repository: https://github.com/PaddlePaddle/PaddleTest
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:45:23+00:00

## Project purpose

. -------------------------------------> 项目根目录 ├── README.md │ ├── distributed/ -------------------------> 分布式测试case │ ├── framework/ -------------------------> 主框架Paddle测试case │ ├── inference/ -------------------------> 预测相关测试case │ ├── lite/ -------------------------> Lite相关测试case │ └── models/ -------------------------> 模型相关的测试case

## Why this project is used

PaddlePaddle TestSuite

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Batchfile, C++
- Frameworks/libraries: Unknown / not established
- Dependency names: allure-pytest, bce-python-sdk, chardet, dataclasses, future, h5py, matplotlib, opencv-python, psutil, pycryptodome, pynvml, pytest, pytest-assume, pytest-html, pytest-repeat, pytest-rerunfailures, pytest-timeout, pyyaml, requests, sentencepiece, wget
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: framework/fdtest/core/__init__.py, framework/fdtest/core/logger.py, framework/fdtest/core/request_template.py, framework/fdtest/core/test_compare_top_logprobs.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/PaddlePaddle/PaddleTest/blob/develop/README.md
- README SHA: a3e1ec396cff621bdf5fc102d38340cd8d1aa4d7
- Manifests: publish_scripts/requirements.txt, distributed/StrategyTest/requirements.txt, inference/python_api_test/requirements.txt, inference/serving_api_test/requirements.txt, models/AutomaticTestSystem/requirements.txt, models/PaddleClas_restruct/requirements.txt
- Sampled source files: framework/fdtest/core/__init__.py, framework/fdtest/core/logger.py, framework/fdtest/core/request_template.py, framework/fdtest/core/test_compare_top_logprobs.py
- Git tree state: captured
- Evidence fingerprint: cf385150f12d910b174fd52c40897ea3ad74ff538fd748ed3906335084988b27

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
