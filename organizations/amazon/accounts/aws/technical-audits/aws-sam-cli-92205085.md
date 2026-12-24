# aws/aws-sam-cli

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sam-cli
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:11:23+00:00

## Project purpose

Installation | Blogs | Videos | AWS Docs | Roadmap | Try It Out

## Why this project is used

CLI tool to build, test, debug, and deploy Serverless applications using AWS SAM

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Java, Ruby, Makefile, PowerShell, C#, Go, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, PyYAML, aws-sam-translator, aws_lambda_builders, boto3, boto3-stubs, cfn-lint, chevron, click, cookiecutter, dateparser, docker, esbuild, jmespath, jsonschema, pyopenssl, python-dotenv, regex, requests, rich, ruamel_yaml, tomlkit, typing_extensions, tzlocal, watchdog
- Build/package tools: Docker build configuration, Bundler manifest, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samcli/lib/init/templates/cookiecutter-aws-sam-hello-golang/{{cookiecutter.project_name}}/hello-world/main.go, samcli/lib/init/templates/cookiecutter-aws-sam-hello-nodejs/{{cookiecutter.project_name}}/hello-world/app.js, samcli/lib/init/templates/cookiecutter-aws-sam-hello-python/{{cookiecutter.project_name}}/hello_world/app.py, samcli/__main__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sam-cli/blob/develop/README.md
- README SHA: f1f1f1c7c95ebafeca97111be38e41d6a506458c
- Manifests: Makefile, pyproject.toml, setup.py, tests/end_to_end/testdata/esbuild-datadog-integration/package.json, tests/integration/testdata/buildcmd/Gemfile, tests/integration/testdata/invoke/Dockerfile
- Sampled source files: samcli/lib/init/templates/cookiecutter-aws-sam-hello-golang/{{cookiecutter.project_name}}/hello-world/main.go, samcli/lib/init/templates/cookiecutter-aws-sam-hello-nodejs/{{cookiecutter.project_name}}/hello-world/app.js, samcli/lib/init/templates/cookiecutter-aws-sam-hello-python/{{cookiecutter.project_name}}/hello_world/app.py, samcli/__main__.py
- Git tree state: captured
- Evidence fingerprint: 27bf512dbab8927eb3efe077a2a988bec309d8ad80e4278d59ff8c7bd3b9ebbf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
