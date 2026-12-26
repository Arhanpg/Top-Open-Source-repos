# awslabs/aws-orbit-workbench

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-orbit-workbench
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:43:32+00:00

## Project purpose

AWS Orbit Workbench is currently archived and is accessible via READ-ONLY means.

## Why this project is used

A Data Platform built for AWS, powered by Kubernetes.

## Core features

- Collaborative Team Spaces: Collaborative Team Spaces
  - Evidence: README.md#Feature List **
- Isolated Team spaces with pre-provisioned access to data sources: Isolated Team spaces with pre-provisioned access to data sources
  - Evidence: README.md#Feature List **
- Team isolation enforced by EKS Namespace as well as AWS constructs such as security groups and roles: Team isolation enforced by EKS Namespace as well as AWS constructs such as security groups and roles
  - Evidence: README.md#Feature List **
- Shared file system between team users via EFS: Shared file system between team users via EFS
  - Evidence: README.md#Feature List **
- Scratch shared space for your team only on S3 with defined expiration time: Scratch shared space for your team only on S3 with defined expiration time
  - Evidence: README.md#Feature List **
- Jupyter Plugin to support users with Kubernetes (Jobs, Pods, Volumes and more ): Jupyter Plugin to support users with Kubernetes (Jobs, Pods, Volumes and more )
  - Evidence: README.md#Feature List **
- Build your own docker image using Orbit CLI on a remote AWS codebuild and into ECR Repository: Build your own docker image using Orbit CLI on a remote AWS codebuild and into ECR Repository
  - Evidence: README.md#Feature List **
- Support for GPU Node pools: Support for GPU Node pools
  - Evidence: README.md#Feature List **
- Support Dockers with GPU drivers for use of PyTorch, TensorFlow, and others: Support Dockers with GPU drivers for use of PyTorch, TensorFlow, and others
  - Evidence: README.md#Feature List **
- Shared node pools for all teams with storage isolation: Shared node pools for all teams with storage isolation
  - Evidence: README.md#Feature List **
- Auto-Scaling EKS Node pools (coming soon): Auto-Scaling EKS Node pools (coming soon)
  - Evidence: README.md#Feature List **
- Jupyter Hub integration with SSO Providers via Cognito: Jupyter Hub integration with SSO Providers via Cognito
  - Evidence: README.md#Feature List **
- Ability to map SSO Group to a team to control authentication: Ability to map SSO Group to a team to control authentication
  - Evidence: README.md#Feature List **
- Deployment of all AWS and EKS resources via a simple declarative manifest: Deployment of all AWS and EKS resources via a simple declarative manifest
  - Evidence: README.md#Feature List **
- Ability to add and remove teams dynamically: Ability to add and remove teams dynamically
  - Evidence: README.md#Feature List **

## Technology stack

- Languages: Python, TypeScript, Shell, Smarty, Dockerfile, Jupyter Notebook, HTML, CSS, Mustache, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @ant-design/icons, @jupyterlab/application, @jupyterlab/builder, @jupyterlab/coreutils, @jupyterlab/launcher, @jupyterlab/mainmenu, @jupyterlab/services, @jupyterlab/ui-components, @langleyfoxall/react-dynamic-data-table, @types/uuid, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, antd, anyio, appnope, argon2-cffi, attrs, axios, babel, backcall, bleach, boto3, botocore, cachetools, certifi, cffi, cfn-flip, charset-normalizer, click, debugpy, decorator, defusedxml, entrypoints, eslint, eslint-config-prettier, eslint-plugin-prettier, google-auth, idna, importlib-resources, ipykernel, ipython, ipython-genutils, jedi, jinja2, jmespath, json5, jsonpath-ng, jsonschema, jupyter-client, jupyter-core, jupyter-server, jupyterlab, jupyterlab-pygments, jupyterlab-server, kubernetes, markupsafe, marshmallow, marshmallow-dataclass, marshmallow-enum, matplotlib-inline, mistune, mkdirp, mypy-extensions, nbclassic, nbclient, nbconvert, nbformat, nest-asyncio, notebook, npm-run-all, oauthlib, packaging, pandocfilters, parso, pexpect, pickleshare, ply, prettier, prometheus-client, prompt-toolkit, ptyprocess, pyasn1, pyasn1-modules, pycparser, pygments, pyparsing, pyrsistent, python-dateutil, python-slugify, pytz, pyyaml, pyyaml-include, pyzmq, react-json-view, react-table, requests, requests-oauthlib, rimraf, rsa, s3transfer, send2trash, six, sniffio, terminado, testpath, text-unidecode, tornado, tqdm, traitlets, typeguard, typescript, typing-extensions, typing-inspect, urllib3, uuid, wcwidth, webencodings, websocket-client, zipp
- Build/package tools: npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: images/orbit-controller/src/orbit_controller/server.py, jupyterlab_orbit/src/index.ts, cli/aws_orbit/__main__.py, jupyterlab_orbit/style/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-orbit-workbench/blob/main/README.md
- README SHA: b17f7f4c68f30be692e33b0e684713900958cf07
- Manifests: cli/pyproject.toml, cli/requirements.txt, cli/setup.py, jupyterlab_orbit/package.json, jupyterlab_orbit/pyproject.toml, jupyterlab_orbit/requirements.txt
- Sampled source files: images/orbit-controller/src/orbit_controller/server.py, jupyterlab_orbit/src/index.ts, cli/aws_orbit/__main__.py, jupyterlab_orbit/style/index.js
- Git tree state: captured
- Evidence fingerprint: 6514b78c5613eba6e2960dff05f5052dbb59e84948e619cea860cb2ee5a96b8e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
