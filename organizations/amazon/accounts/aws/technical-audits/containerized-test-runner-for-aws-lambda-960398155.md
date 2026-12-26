# aws/containerized-test-runner-for-aws-lambda

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/containerized-test-runner-for-aws-lambda
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:52:35+00:00

## Project purpose

This action runs containerized tests. This is useful for testing how the Runtime Interface Client responds to different events. This action is used by public runtimes.

## Why this project is used

This action runs containerized tests. This is useful for testing how the Runtime Interface Client responds to different events. This action is used by public runtimes.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile, JavaScript, Dockerfile, Hurl, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: jq, requests
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/containerized_test_runner/cli.py, src/containerized_test_runner/main.py, src/containerized_test_runner/__init__.py, src/containerized_test_runner/docker.py

## Setup and usage

- Usage: To use this action in your GitHub workflow, add the following step:
- Usage: uses: aws/containerized-test-runner-for-aws-lambda@v1-rc1
- Usage: suiteFileArray: '["./test/suites/*.json"]'
- Usage: dockerImageName: 'local/test'
- Usage: taskFolder: './test/dockerized/tasks'
- Usage: Use the --scenario-dir option to specify a directory containing Python scenario files:
- Usage: python -m containerized_test_runner.cli --test-image my-lambda:latest --scenario-dir ./scenarios

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/containerized-test-runner-for-aws-lambda/blob/main/README.md
- README SHA: 417e03fa8af3ad422a341b42684290ace56cd8ce
- Manifests: Dockerfile, Makefile, pyproject.toml
- Sampled source files: src/containerized_test_runner/cli.py, src/containerized_test_runner/main.py, src/containerized_test_runner/__init__.py, src/containerized_test_runner/docker.py
- Git tree state: captured
- Evidence fingerprint: 03b482571ee6b86de75ebf73070a4138a7b209616b94c386e0e39147f6601469

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
