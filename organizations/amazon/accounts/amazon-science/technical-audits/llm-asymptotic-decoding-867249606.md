# amazon-science/llm-asymptotic-decoding

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/llm-asymptotic-decoding
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:20:29+00:00

## Project purpose

Assuming you have a series of LLMs with different sizes that are trained on the same data and you want to increase the factuality and diversity of the text sampled from your largest LLM. Then, consider to use our proposed REAL sampling and/or APD sampling. In FactualityPrompt, we show that APD + REAL sampling outperforms 13 state-of-the-art sampling methods. Our baselines include typical (Meister et al., 2022), eta (Hewitt et al., 2022), EDT (Zhang et al., 2024), adaptive (Zhu et al., 2024), microstat (Basu et al., 2021), EAD w/o ELI (Arora et al., 2023) factual (Lee et al., 2022) top-p (Holtzman et al., 2020), top-k (Fan et al., 2018), and temperature sampling; contrastive search (Su and Collier, 2022) , contrastive decoding (CD) (Li et al., 2022), and DoLa (Chuang et al., 2023). We show that APD + REAL sampling makes Pythia 6.9B simultaneously achieve the factuality of greedy sampling 

## Why this project is used

Assuming you have a series of LLMs with different sizes that are trained on the same data and you want to increase the factuality and diversity of the text sampled from your largest LLM. Then, consider to use our proposed REAL sampling and/or APD sampling. In FactualityPrompt, we show that APD + REAL sampling outperforms 13 state-of-the-art sampling methods. Our baselines include typical (Meister et al., 2022), eta (Hewitt et al., 2022), EDT (Zhang et al., 2024), adaptive (Zhu et al., 2024), microstat (Basu et al., 2021), EAD w/o ELI (Arora et al., 2023) factual (Lee et al., 2022) top-p (Holtzman et al., 2020), top-k (Fan et al., 2018), and temperature sampling; contrastive search (Su and Collier, 2022) , contrastive decoding (CD) (Li et al., 2022), and DoLa (Chuang et al., 2023). We show that APD + REAL sampling makes Pythia 6.9B simultaneously achieve the factuality of greedy sampling 

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell, Dockerfile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Babel, Cython, Jinja2, MarkupSafe, Pillow, PyYAML, Pygments, QtPy, Send2Trash, _libgcc_mutex, _openmp_mutex, absl-py, accelerate, aiohttp, aiosignal, allennlp, antlr4-python3-runtime, anyio, argon2-cffi, argon2-cffi-bindings, arrow, asttokens, async-lru, async-timeout, attrs, babel, backcall, beautifulsoup4, bitarray, bleach, blis, bs4, bzip2, ca-certificates, catalogue, certifi, cffi, charset-normalizer, click, cloudpathlib, cmake, colorama, comm, confection, contourpy, cycler, cymem, cysignals, cython, data, datasets, debugpy, decorator, deepspeed, defusedxml, dill, distro, docopt, en-core-web-sm, evaluate, exceptiongroup, executing, fairseq, faiss-cpu, fastjsonschema, fever-drqa, fever-scorer, filelock, fonttools, fqdn, frozenlist, fsspec, funcsigs, future, gensim, h11, hjson, httpcore, httpx, huggingface-hub, hydra-core, idna, importlib-metadata, importlib-resources, ipykernel, ipython, ipywidgets, isoduration, jedi, jinja2, joblib, json5, jsonpointer, jsonschema, jsonschema-specifications, jupyter, jupyter-client, jupyter-console, jupyter-core, jupyter-events, jupyter-lsp, jupyter-server, jupyter-server-terminals, jupyter_client, jupyter_core, jupyter_server, jupyter_server_terminals, jupyterlab, jupyterlab-pygments, jupyterlab-server, jupyterlab-widgets, jupyterlab_pygments, jupyterlab_server, kiwisolver, langcodes, latex, ld_impl_linux-64, libffi, pyfasttext, spacy
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: AP_sampling/src/collect_top_prob.py, AP_sampling/src/data_utils.py, AP_sampling/src/example_APD_REAL.py, AP_sampling/src/factual_gen/gen_fp.py

## Setup and usage

- Usage: To run our code, please follow the instructions in the README.md of each folder.
- Usage: We first write the REAL sampling code in the REAL_sampling folder and revise the code for APD sampling in the AP_sampling folder. As a result, AP_sampling also includes the inference code of REAL sampling. We also slightly modify the code of FactualityPrompt (https://github.com/nayeon7lee/FactualityPrompt) to make it easier to run.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/llm-asymptotic-decoding/blob/main/README.md
- README SHA: 87fd57a3eedb6311dd297a2e29c18f03ac0f0f99
- Manifests: AP_sampling/requirements.txt, FactualityPrompt/Dockerfile, REAL_sampling/requirements.txt, FactualityPrompt/fever_athene/Dockerfile, FactualityPrompt/fever_athene/requirements.txt
- Sampled source files: AP_sampling/src/collect_top_prob.py, AP_sampling/src/data_utils.py, AP_sampling/src/example_APD_REAL.py, AP_sampling/src/factual_gen/gen_fp.py
- Git tree state: captured
- Evidence fingerprint: f05167a7e2b2af05ceaf706db3b58dc8d70264145c04cfedbf6a560a3decb2b4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
