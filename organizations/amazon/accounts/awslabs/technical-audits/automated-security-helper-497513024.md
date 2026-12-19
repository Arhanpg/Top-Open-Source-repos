# awslabs/automated-security-helper

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/automated-security-helper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:56:46+00:00

## Project purpose

Automated Security Helper, the agentic security harness: open-source orchestration for code, infrastructure, secret, and dependency scanners.

## Why this project is used

ASH is an extensible, open source SAST, SCA, and IaC security scanner orchestration engine.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, HTML, Shell, HCL, PowerShell, Dockerfile, Ruby, Jupyter Notebook, Nix, CSS, JavaScript, Jinja, Go, Groovy, Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, GitPython, attrs, aws-cdk, aws-cdk-lib, boto3, cattrs, cdk-nag, cfn-flip, constructs, cryptography, defusedxml, detect-secrets, docker, email-validator, gitdb, igittigitt, importlib-metadata, jest, jsii, jsii-pacmak, jsii-rosetta, jsonpatch, jsonschema, junitparser, markdown-it-py, mcp, packaging, polars, psutil, pydantic, pyjwt, pyrsistent, python-multipart, requests, rich, textual, tomli, ts-jest, ts-node, typer, typescript, uv, uvicorn
- Build/package tools: Docker build configuration, Bundler manifest, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deploy/cdk-constructs/src/index.ts, ash-agent-plugins/agentic-coding/transpiler/transpiler/cli.py, automated_security_helper/cli/main.py, automated_security_helper/core/__init__.py

## Setup and usage

- Quick start: Use Python 3.11 to 3.14 and pipx.
- Quick start: For container mode, also install an OCI-compatible runtime such as Docker,
- Quick start: pipx install git+https://github.com/awslabs/automated-security-helper.git@v3.8.0

## Limitations and caveats

- Automated Security Helper (ASH): Automated Security Helper, the agentic security harness: open-source orchestration for code, infrastructure, secret, and dependency scanners.
- Automated Security Helper (ASH): [](https://github.com/awslabs/automated-security-helper/actions/workflows/ash-unified-ci.yml)
- Automated Security Helper (ASH): [](https://github.com/awslabs/automated-security-helper/actions/workflows/ash-install-methods.yml)
- Automated Security Helper (ASH): Quick start · Reports · Integrations · Configuration · Documentation
- yaml-language-server: $schema=https://raw.githubusercontent.com/awslabs/automated-security-helper/refs/heads/main/automated_security_helper/schemas/AshConfig.json: project_name: my-project
- yaml-language-server: $schema=https://raw.githubusercontent.com/awslabs/automated-security-helper/refs/heads/main/automated_security_helper/schemas/AshConfig.json: severity_threshold: MEDIUM
- yaml-language-server: $schema=https://raw.githubusercontent.com/awslabs/automated-security-helper/refs/heads/main/automated_security_helper/schemas/AshConfig.json: confidence_level: high
- yaml-language-server: $schema=https://raw.githubusercontent.com/awslabs/automated-security-helper/refs/heads/main/automated_security_helper/schemas/AshConfig.json: include_detailed_findings: true

## Evidence and provenance

- README: https://github.com/awslabs/automated-security-helper/blob/main/README.md
- README SHA: 6b5b6306d32781b83eceb31d83c4087e122de236
- Manifests: Dockerfile, pyproject.toml, automated_security_helper/assets/Gemfile, deploy/cdk-constructs/package.json, deploy/cdk/package.json, docs/editor-tests/package.json
- Sampled source files: deploy/cdk-constructs/src/index.ts, ash-agent-plugins/agentic-coding/transpiler/transpiler/cli.py, automated_security_helper/cli/main.py, automated_security_helper/core/__init__.py
- Git tree state: captured
- Evidence fingerprint: 44927ed52b60fc454e305d743e50805614ceef56bc6bbb82dbd7dcdbb59604cf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
