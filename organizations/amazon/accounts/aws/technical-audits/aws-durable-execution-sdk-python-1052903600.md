# aws/aws-durable-execution-sdk-python

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-durable-execution-sdk-python
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:40:40+00:00

## Project purpose

-----

## Why this project is used

Lambda durable functions SDK

## Core features

- **Automatic checkpointing** - Resume execution after Lambda pauses or restarts: **Automatic checkpointing** - Resume execution after Lambda pauses or restarts
  - Evidence: README.md#✨ Key Features
- **Durable steps** - Run work with retry strategies and deterministic replay: **Durable steps** - Run work with retry strategies and deterministic replay
  - Evidence: README.md#✨ Key Features
- **Waits and callbacks** - Pause for time or external signals without blocking Lambda: **Waits and callbacks** - Pause for time or external signals without blocking Lambda
  - Evidence: README.md#✨ Key Features
- **Parallel and map operations** - Fan out work with configurable completion criteria: **Parallel and map operations** - Fan out work with configurable completion criteria
  - Evidence: README.md#✨ Key Features
- **Child contexts** - Structure complex workflows into isolated subflows: **Child contexts** - Structure complex workflows into isolated subflows
  - Evidence: README.md#✨ Key Features
- **Replay-safe logging** - Use context.logger for structured, de-duplicated logs: **Replay-safe logging** - Use context.logger for structured, de-duplicated logs
  - Evidence: README.md#✨ Key Features
- **Local and cloud testing** - Validate workflows with the testing SDK: **Local and cloud testing** - Validate workflows with the testing SDK
  - Evidence: README.md#✨ Key Features

## Technology stack

- Languages: Python, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-durable-execution-sdk-python, aws-durable-execution-sdk-python-otel, aws-durable-execution-sdk-python-telemetry-exporter, aws-durable-execution-sdk-python-testing, boto3
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/aws-durable-execution-sdk-python-testing/src/aws_durable_execution_sdk_python_testing/cli.py, packages/aws-durable-execution-sdk-python-testing/src/aws_durable_execution_sdk_python_testing/web/server.py, packages/aws-durable-execution-sdk-python-examples/agentcore-agent/app.py, packages/aws-durable-execution-sdk-python-examples/cli.py

## Setup and usage

- 🚀 Quick Start: Install the execution SDK:
- 🚀 Quick Start: pip install aws-durable-execution-sdk-python
- 🚀 Quick Start: Create a durable Lambda handler:
- 🚀 Quick Start: from aws_durable_execution_sdk_python import (
- 🚀 Quick Start: from aws_durable_execution_sdk_python.config import Duration
- 🚀 Quick Start: def validate_order(step_ctx: StepContext, order_id: str) -> dict:
- 🚀 Quick Start: step_ctx.logger.info("Validating order", extra={"order_id": order_id})
- 🚀 Quick Start: return {"order_id": order_id, "valid": True}

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-durable-execution-sdk-python/blob/main/README.md
- README SHA: 7dfaf1fe4ec5bc482c3b7725b71ef3113dfe232c
- Manifests: pyproject.toml, packages/aws-durable-execution-sdk-python-compute-worker/pyproject.toml, packages/aws-durable-execution-sdk-python-conformance-tests-otel/pyproject.toml, packages/aws-durable-execution-sdk-python-conformance-tests-telemetry/pyproject.toml, packages/aws-durable-execution-sdk-python-conformance-tests/pyproject.toml, packages/aws-durable-execution-sdk-python-examples/pyproject.toml
- Sampled source files: packages/aws-durable-execution-sdk-python-testing/src/aws_durable_execution_sdk_python_testing/cli.py, packages/aws-durable-execution-sdk-python-testing/src/aws_durable_execution_sdk_python_testing/web/server.py, packages/aws-durable-execution-sdk-python-examples/agentcore-agent/app.py, packages/aws-durable-execution-sdk-python-examples/cli.py
- Git tree state: captured
- Evidence fingerprint: 772cdd6f73cbdaa07924dec0edd968f7fab6384cde955ca3454ccf50a7897176

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
