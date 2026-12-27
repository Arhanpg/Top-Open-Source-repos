# aws/graph-notebook

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/graph-notebook
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:07:13+00:00

## Project purpose

The graph notebook provides an easy way to interact with graph databases using Jupyter notebooks. Using this open-source Python package, you can connect to any graph database that supports the Apache TinkerPop, openCypher or the RDF SPARQL graph models. These databases could be running locally on your desktop or in the cloud. Graph databases can be used to explore a variety of use cases including knowledge graphs and identity graphs.

## Why this project is used

Library extending Jupyter notebooks to integrate with Apache TinkerPop, openCypher, and RDF SPARQL.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, TypeScript, JavaScript, HTML, Shell, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @jupyter-widgets/base, @jupyterlab/application, @jupyterlab/builder, @lumino/application, @lumino/widgets, @types/backbone, @types/chai, @types/feather-icons, @types/jquery, @types/jqueryui, @types/json-schema, @types/lodash, @types/mocha, @types/node, @types/webpack-env, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, Jinja2, SPARQLWrapper, async-timeout, boto3, botocore, chai, css-loader, eslint, eslint-config-prettier, eslint-plugin-prettier, eslint-webpack-plugin, feather-icons, fs-extra, gremlinpython, ipyfilechooser, ipykernel, ipython, ipywidgets, itables, jedi, jquery, jquery-ui, json-repair, json-schema, jupyter-server, jupyter-server-proxy, jupyter_client, jupyterlab, jupyterlab-widgets, karma, karma-chai, karma-firefox-launcher, karma-mocha, karma-mocha-reporter, karma-sinon, karma-sourcemap-loader, karma-webpack, lodash, mkdirp, mocha, nbclassic, nbclient, nbconvert, neo4j, nest_asyncio, networkx, notebook, npm-run-all, numpy, opencollective, pandas, plotly, prettier, rdflib, requests, rimraf, sinon, source-map-loader, style-loader, stylelint, stylelint-config-recommended, stylelint-config-standard, stylelint-csstree-validator, stylelint-prettier, ts-loader, typescript, vis-data, vis-network, vis-util, webpack, webpack-cli, webpack-dev-server
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/graph_notebook/widgets/src/index.ts, src/graph_notebook/__init__.py, src/graph_notebook/configuration/__init__.py, src/graph_notebook/configuration/generate_config.py

## Setup and usage

- Installation: Follow the instructions for either Jupyter Classic Notebook or JupyterLab based on your requirements.
- install pyenv-virtualenv - https://github.com/pyenv/pyenv-virtualenv?tab=readme-ov-file#installation: pyenv install 3.10.13 # Only if not already installed; this can be any supported Python 3 version in Prerequisites
- install pyenv-virtualenv - https://github.com/pyenv/pyenv-virtualenv?tab=readme-ov-file#installation: pyenv virtualenv 3.10.13 build-graph-notebook
- install pyenv-virtualenv - https://github.com/pyenv/pyenv-virtualenv?tab=readme-ov-file#installation: pyenv local build-graph-notebook

## Limitations and caveats

- Install legacy version for JupyterLab 3.x compatibility: pip install "graph-notebook<5.0.0"

## Evidence and provenance

- README: https://github.com/aws/graph-notebook/blob/main/README.md
- README SHA: b82363c1547fc6c1058c8e4c875916b13dd0cd71
- Manifests: Dockerfile, pyproject.toml, requirements.txt, src/graph_notebook/widgets/package.json
- Sampled source files: src/graph_notebook/widgets/src/index.ts, src/graph_notebook/__init__.py, src/graph_notebook/configuration/__init__.py, src/graph_notebook/configuration/generate_config.py
- Git tree state: captured
- Evidence fingerprint: e5ff51a328fc84598e025ba17d27a9b4d50604c6395fca92ed00ad7839d8742e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
