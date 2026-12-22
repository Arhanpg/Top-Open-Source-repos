# amazon-science/owen-shapley-policy-optimization

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/owen-shapley-policy-optimization
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:34:27+00:00

## Project purpose

This repository implements **Owen-Shapley Policy Optimization (OSPO)** for training large language models on the Amazon ESCI (Shopping Queries) dataset. OSPO addresses the credit assignment gap in reinforcement learning for search query generation by redistributing sequence-level rewards based on tokens' marginal contributions to retrieval outcomes.

## Why this project is used

This repository implements **Owen-Shapley Policy Optimization (OSPO)** for training large language models on the Amazon ESCI (Shopping Queries) dataset. OSPO addresses the credit assignment gap in reinforcement learning for search query generation by redistributing sequence-level rewards based on tokens' marginal contributions to retrieval outcomes.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: GitPython, Jinja2, MarkupSafe, PyYAML, Pygments, Send2Trash, accelerate, aiohappyeyeballs, aiohttp, aiosignal, annotated-types, anyio, argon2-cffi, argon2-cffi-bindings, arrow, asttokens, async-lru, attrs, babel, beautifulsoup4, bitsandbytes, bleach, blis, catalogue, certifi, cffi, charset-normalizer, click, cloudpathlib, comm, confection, cut-cross-entropy, cymem, datasets, debugpy, decorator, defusedxml, diffusers, dill, distro, docstring_parser, en_core_web_sm, executing, faiss, faiss-cpu, fastjsonschema, filelock, fqdn, frozenlist, fsspec, gitdb, h11, hf-xet, hf_transfer, httpcore, httpx, huggingface-hub, idna, importlib_metadata, ipykernel, ipython, ipython-genutils, ipython_pygments_lexers, ipywidgets, isoduration, jedi, jiter, joblib, json5, jsonpointer, jsonschema, jsonschema-specifications, jupyter, jupyter-console, jupyter-events, jupyter-highlight-selected-word, jupyter-lsp, jupyter_client, jupyter_contrib_core, jupyter_contrib_nbextensions, jupyter_core, jupyter_nbextensions_configurator, jupyter_server, jupyter_server_terminals, jupyterlab, jupyterlab_pygments, jupyterlab_server, jupyterlab_widgets, langcodes, language_data, lark, lxml, marisa-trie, markdown-it-py, matplotlib-inline, mdurl, mistune, mpmath, msgspec, multidict
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/esci_search/data_processing/build_index.py, src/esci_search/data_processing/create_item_metadata.py, src/esci_search/data_processing/data_process.sh, src/esci_search/data_processing/generate_dpo_sft_data.py

## Setup and usage

- Amazon Reviews 2023 Dataset Usage: **Important Note:** While this pipeline references the Amazon Reviews 2023 dataset, it does **NOT** use customer review data. We only extract:
- Amazon Reviews 2023 Dataset Usage: 1. **ASIN-to-category mappings** (asin2category.json) - Publicly available product taxonomy
- Amazon Reviews 2023 Dataset Usage: 2. **Product metadata** (meta_*.jsonl files) - Product titles and descriptions from the catalog
- Amazon Reviews 2023 Dataset Usage: No customer reviews, ratings, or review text are accessed or processed. The Amazon Reviews 2023 dataset serves as a source of product catalog information only, which is necessary to enrich ESCI product ASINs with textual metadata for embedding generation.
- Amazon Reviews 2023 Dataset Usage: If you cannot access the Amazon Reviews 2023 dataset, you can alternatively use the ESCI product titles directly, though this may reduce retrieval quality due to less rich metadata.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/owen-shapley-policy-optimization/blob/main/README.md
- README SHA: 4f7563e309b448d11ba20754ff509e86fb60988a
- Manifests: pyproject.toml, requirements.txt, setup.py
- Sampled source files: src/esci_search/data_processing/build_index.py, src/esci_search/data_processing/create_item_metadata.py, src/esci_search/data_processing/data_process.sh, src/esci_search/data_processing/generate_dpo_sft_data.py
- Git tree state: captured
- Evidence fingerprint: d089fcecc3d2e5c847024007c72a3f7b9a69d2afe5c3b21b0b4fbc0f5a03b3b6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
