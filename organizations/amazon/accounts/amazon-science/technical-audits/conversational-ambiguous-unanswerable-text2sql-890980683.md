# amazon-science/conversational-ambiguous-unanswerable-text2sql

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/conversational-ambiguous-unanswerable-text2sql
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:57:18+00:00

## Project purpose

This is a guide for setting up and running the PRACTIQ (Ambiguous and Unanswerable Text-to-SQL) data generation pipeline.

## Why this project is used

This is a guide for setting up and running the PRACTIQ (Ambiguous and Unanswerable Text-to-SQL) data generation pipeline.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: GitPython, Jinja2, Levenshtein, MarkupSafe, Pillow, PyQt5, PyQt5-Qt5, PyQt5_sip, PyYAML, Pygments, absl-py, ai21, aiohappyeyeballs, aiohttp, aiosignal, annotated-types, anthropic, anyio, async-timeout, attrs, backoff, base58, blessed, blis, boto3, botocore, cached-path, cachetools, catalogue, certifi, charset-normalizer, click, cmake, cohere, commonmark, conllu, cymem, datasets, dill, diskcache, distro, docker-pycreds, exceptiongroup, fairscale, fastjsonschema, fastuuid, filelock, frozenlist, fsspec, ftfy, fuzzywuzzy, git-remote-codecommit, gitdb, google-api-core, google-auth, google-cloud-core, google-cloud-storage, google-crc32c, google-resumable-media, googleapis-common-protos, gpustat, grpcio, h11, h5py, httpcore, httpx, huggingface-hub, idna, importlib-metadata, iniconfig, jiter, jmespath, joblib, jsonschema, jsonschema-specifications, jupyter_core, langcodes, lit, litellm, lmdb, loguru, more-itertools, mpmath, multidict, multiprocess, murmurhash, nbformat, nltk, numpy, nvidia-ml-py, openai, packaging, pandas, pathtools, pathy, platformdirs, pluggy, ply, preshed, promise
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/ambiguous/ambiguous_SELECT_column/ambiguous_select_column_main.py, src/ambiguous/ambiguous_VALUES_across_columns/ambiguous_values_across_columns_main.py, src/ambiguous/ambiguous_VALUES_within_column/ambiguous_values_within_column_main.py, src/ambiguous/vague_filter_term/vague_filter_term_main.py

## Setup and usage

- PRACTIQ: Comprehensive Setup and Usage Guide: This is a guide for setting up and running the PRACTIQ (Ambiguous and Unanswerable Text-to-SQL) data generation pipeline.
- PRACTIQ: Comprehensive Setup and Usage Guide: Paper: PRACTIQ: A Practical Conversational Text-to-SQL dataset with Ambiguous and Unanswerable Queries (Dong et al., NAACL 2025)
- Usage: ./test_per_category.sh [n_samples_per_db] [--parallel] [--with-classification]
- Usage: Note that be default, previous LLM call response will be cached, to delete these, run:
- Usage: rm -rf src/.vscode/.litellm_cache # remove litellm cache
- Usage: rm -rf .vscode/.litellm_cache # remove litellm cache
- Usage: clean_caches.sh # remove simple cache
- Usage: - n_samples_per_db: Number of questions to sample PER DATABASE (default: 3)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/conversational-ambiguous-unanswerable-text2sql/blob/main/README.md
- README SHA: b1615c27c7288de81745d76e3de9e3f78336638b
- Manifests: requirements.txt
- Sampled source files: src/ambiguous/ambiguous_SELECT_column/ambiguous_select_column_main.py, src/ambiguous/ambiguous_VALUES_across_columns/ambiguous_values_across_columns_main.py, src/ambiguous/ambiguous_VALUES_within_column/ambiguous_values_within_column_main.py, src/ambiguous/vague_filter_term/vague_filter_term_main.py
- Git tree state: captured
- Evidence fingerprint: fef5c8dc79e563b92f2d8170849498d3e69b61852df50ec328aa7df06140a9d1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
