# SAP-samples/tabular-ai-recpfn

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/tabular-ai-recpfn
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:20:37+00:00

## Project purpose

RecPFN is a lightweight in-context learning (ICL) recommender system that performs single-pass next-item prediction using a small support set. It adapts to new domains at inference time without per-domain fine-tuning, using a transformer architecture trained on synthetic sequential interaction data.

## Why this project is used

Experimental codebase for RecPFN: Prior-Fitted Networks for In-Context-Based Recommendations

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, GitPython, Jinja2, Mako, MarkupSafe, PyYAML, Pygments, SQLAlchemy, Werkzeug, accelerate, aiohappyeyeballs, aiohttp, aiosignal, alembic, annotated-doc, annotated-types, antlr4-python3-runtime, anyio, asttokens, attrs, blinker, blobfile, cachetools, certifi, charset-normalizer, click, cloudpickle, comm, contourpy, cupy-cuda12x, cuvs-cu12, cycler, databricks-sdk, datasets, debugpy, decorator, dill, docker, executing, fastapi, fastrlock, filelock, fonttools, frozenlist, fsspec, gitdb, google-auth, graphene, graphql-core, graphql-relay, greenlet, gunicorn, h11, hf-xet, hf_transfer, huggingface-hub, idna, importlib_metadata, ipykernel, ipython, ipython_pygments_lexers, itsdangerous, jedi, joblib, jupyter_client, jupyter_core, kagglehub, kiwisolver, lxml, matplotlib, matplotlib-inline, mlflow, mlflow-skinny, mlflow-tracing, mpmath, multidict, multiprocess, nest-asyncio, networkx, nltk, numpy, omegaconf, opentelemetry-api, opentelemetry-sdk, opentelemetry-semantic-conventions, packaging, pandas, parso, pexpect, pillow, platformdirs, prompt_toolkit, propcache, protobuf, psutil, ptyprocess, pure_eval, pyarrow, pyarrow-hotfix, pyasn1
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/__init__.py, src/architecture/__init__.py, src/architecture/base.py

## Setup and usage

- Download and Installation: git clone https://github.com/SAP-samples/tabular-ai-recpfn.git
- Download and Installation: pip install -r requirements.txt
- Quickstart: Edit src/main.py to set your dataset paths and llm name, then run:
- Quickstart: Training is controlled by the if False: block in main.py — set to True to enable. Two training stages are supported: Stage 1 uses random_graph priors only; Stage 2 adds latent_factor priors. Evaluation runs automatically after training.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/tabular-ai-recpfn/blob/main/README.md
- README SHA: 1a28a16d441fd509a72a2993d4d8cca390bb4709
- Manifests: requirements.txt
- Sampled source files: src/main.py, src/architecture/__init__.py, src/architecture/base.py
- Git tree state: captured
- Evidence fingerprint: d592bbf4dc0944a2579eef9690126142d4e65a2ba2572def790dba614e64bb1e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
