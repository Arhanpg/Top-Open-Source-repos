# amazon-science/carbon-assessment-with-ml

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/carbon-assessment-with-ml
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:52:58+00:00

## Project purpose

This code repository presents a machine learning based method for selection of an Environmental Impact Factor (EIF) for a given product, material, or activity, which is a fundamental step of carbon footprinting. The code documents the methods in the following research papers.

## Why this project is used

CaML: Carbon Footprinting of Household Products with Zero-Shot Semantic Text Similarity

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: GitPython, Jinja2, MarkupSafe, PyYAML, Pygments, SQLAlchemy, aiohttp, aiosignal, annotated-types, anyio, asttokens, attrs, awscli, blis, boto3, botocore, catalogue, certifi, charset-normalizer, click, cloudpathlib, cohere-aws, colorama, confection, cymem, dataclasses-json, decorator, et-xmlfile, executing, fastapi, filelock, frozenlist, fsspec, gitdb, h11, httpcore, httpx, huggingface-hub, idna, ipdb, ipython, ipywidgets, jedi, jmespath, joblib, jsonpatch, jsonpointer, jsonschema, jsonschema-specifications, jupyter, langchain, langchain-aws, langchain-cli, langchain-community, langchain-core, langchain-text-splitters, langcodes, langserve, langsmith, language_data, libcst, marisa-trie, markdown-it-py, marshmallow, matplotlib-inline, mdurl, mpmath, multidict, murmurhash, mypy-extensions, networkx, nltk, numpy, openpyxl, orjson, packaging, pandas, parso, pexpect, pillow, preshed, prompt_toolkit, ptyprocess, pure-eval, pydantic, pydantic_core, pyproject-toml, python-dateutil, pytz, rank-bm25, referencing, regex, requests, rich, rpds-py, s3fs, s3transfer, safetensors, scikit-learn, scipy, sentence-transformers, shellingham, six, smart-open, tqdm, xlrd
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: parakeet/src/__init__.py, parakeet/src/assistant.py, parakeet/src/generate_ranked_preds.py, parakeet/src/prompts.py

## Setup and usage

- Installation: Required packages are given in requirements.txt
- Installation: Run the following commands to install the package:
- Installation: git clone https://github.com/amazon-science/carbon-assessment-with-ml.git
- Installation: cd carbon-assessment-with-ml
- Installation: pip install -r requirements.txt
- Getting Started: For EIO-LCA use: caml/demo.ipynb\
- Getting Started: for process LCA use: flamingo/process/generate_ranked_preds.ipynb

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/carbon-assessment-with-ml/blob/main/README.md
- README SHA: cfbf1dd2909901610c0e117797b93a6aa22f5188
- Manifests: requirements.txt, setup.py, parakeet/requirements.txt
- Sampled source files: parakeet/src/__init__.py, parakeet/src/assistant.py, parakeet/src/generate_ranked_preds.py, parakeet/src/prompts.py
- Git tree state: captured
- Evidence fingerprint: 450f9c78a2a9785c92139e2744d3881c707784306dca0cecd1dbf03e08005b3f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
