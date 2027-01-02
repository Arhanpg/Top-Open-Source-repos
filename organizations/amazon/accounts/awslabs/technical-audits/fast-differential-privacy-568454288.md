# awslabs/fast-differential-privacy

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/fast-differential-privacy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:45:20+00:00

## Project purpose

*Fast Differential Privacy* (**fastDP**) is a library that allows differentially private optimization of PyTorch models, with a few additional lines of code. The goal of this library is to make DP deep learning as similar to the standard non-private learning as possible, in terms of **speed, memory cost, scalability, accuracy and hyperparameter-tuning**. It supports all PyTorch optimizers, popular models in TIMM, torchvision, HuggingFace (up to supported modules), multiple privacy accountants, multiple clipping functions/styles, most parameter-efficient training methods, and distribute solutions such as DeepSpeed and FSDP. The library has provably little overhead in terms of training time and memory cost, compared with the standard non-private optimization.

## Why this project is used

Fast, memory-efficient, scalable optimization of deep learning with differential privacy

## Core features

- This library enables large model training in the **multi-GPU distributed setting** and **supports mixed precision training** under DeepSpeed and FSDP.: This library enables large model training in the **multi-GPU distributed setting** and **supports mixed precision training** under DeepSpeed and FSDP.
  - Evidence: README.md#Highlights
- This library enables DP training to have almost **the same time and space complexity** as the standard non-private training. This is achieved by three key techn: This library enables DP training to have almost **the same time and space complexity** as the standard non-private training. This is achieved by three key techniques as described in [4]: mixed ghost norm, book-keeping, and ghost differentiation. In practice, we observe <20% memory overhead and <25% slowdown across different tasks.
  - Evidence: README.md#Highlights
- Specifically, this library overcomes the severe memory issues of large model (commonly encountered by Opacus, which computes the per-sample gradients) and high : Specifically, this library overcomes the severe memory issues of large model (commonly encountered by Opacus, which computes the per-sample gradients) and high dimensional data (commonly encountered by ghost clipping, e.g. in Private transformers), by leveraging the mixed ghost norm trick [3,8].
  - Evidence: README.md#Highlights
- We **support all optimizers** in torch.optim (SGD, Adam, AdaGrad,...) and a wide range of **models** (BERT, RoBERTa, GPT, ViT, BEiT, CrossViT, DEiT, ResNet, VGG: We **support all optimizers** in torch.optim (SGD, Adam, AdaGrad,...) and a wide range of **models** (BERT, RoBERTa, GPT, ViT, BEiT, CrossViT, DEiT, ResNet, VGG, DenseNet,...), including their parameter-efficient variants. For example, one can run DP bias-term fine-tuning (DP-BiTFiT) by simply freezing non-bias terms, as in examples/image_classification.
  - Evidence: README.md#Highlights

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Pillow, PySocks, PyWavelets, PyYAML, SQLAlchemy, argcomplete, avro-python3, azure-storage-blob, bottle, certifi, chardet, charset-normalizer, click, crcmod, cycler, datasets, deepspeed, diffimg, docopt, fairscale, fastavro, filelock, fire, fusepy, future, gdown, gpytorch, httplib2, idna, imageio, indexed-gzip-fileobj-fork-epicfaace, isodate, joblib, jupyter, jupyterlab, kiwisolver, lazy_loader, markdown2, marshmallow, marshmallow-jsonapi, matplotlib, ml-swissknife, mock, networkx, nltk, numpy, oauth2client, opacus, opt_einsum, packaging, pandas, pathtools, pbr, prv-accountant, psutil, pyasn1, pyasn1-modules, pycparser, pydantic, pydot, pymongo, pyparsing, pytest, python-dateutil, pytz, regex, requests, retry, sacremoses, scikit-image, scikit-learn, scipy, seaborn, selenium, sentence-transformers, sentencepiece, sentry-sdk, six, termcolor, threadpoolctl, tifffile, tokenizers, torch, tqdm, transformers, typing-extensions, urllib3, watchdog, websocket-client
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: fastDP/__init__.py, fastDP/accounting/__init__.py, fastDP/accounting/accounting_manager.py, fastDP/accounting/rdp_accounting.py

## Setup and usage

- Installation.: To install the library after Git clone, run
- Installation.: python -m setup develop
- Installation.: > :warning: **NOTE**: We strongly recommend Python>=3.8 and torch<=1.11 (it is a known issue that torch 1.12 can slow down as much as 3 times).
- Getting started: To train a model with differential privacy, simply create a PrivacyEngine and continue the standard training pipeline:
- Getting started: from fastDP import PrivacyEngine
- Getting started: optimizer = SGD(model.parameters(), lr=0.05)
- Getting started: privacy_engine = PrivacyEngine(
- Getting started: clipping_fn='automatic',

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/fast-differential-privacy/blob/main/README.md
- README SHA: 83e0f8ee04400a97c4a7735a20547308b8dd7e12
- Manifests: requirements.txt, setup.py, examples/requirements.txt
- Sampled source files: fastDP/__init__.py, fastDP/accounting/accounting_manager.py, fastDP/accounting/rdp_accounting.py
- Git tree state: captured
- Evidence fingerprint: 5912f5b42b4a612f437b08c1e8fec4002b32c60b587b2d9040e3bf61593d847b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
