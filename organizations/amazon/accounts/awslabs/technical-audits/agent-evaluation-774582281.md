# awslabs/agent-evaluation

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/agent-evaluation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:12:30+00:00

## Project purpose

Agent Evaluation is a generative AI-powered framework for testing virtual agents.

## Why this project is used

A generative AI-powered framework for testing virtual agents.

## Core features

- Built-in support for popular AWS services including Amazon Bedrock, Amazon Q Business, and Amazon SageMaker. You can also bring your own agent to test using Age: Built-in support for popular AWS services including Amazon Bedrock, Amazon Q Business, and Amazon SageMaker. You can also bring your own agent to test using Agent Evaluation.
  - Evidence: README.md#✨ Key features
- Orchestrate concurrent, multi-turn conversations with your agent while evaluating its responses.: Orchestrate concurrent, multi-turn conversations with your agent while evaluating its responses.
  - Evidence: README.md#✨ Key features
- Define hooks to perform additional tasks such as integration testing.: Define hooks to perform additional tasks such as integration testing.
  - Evidence: README.md#✨ Key features
- Can be incorporated into CI/CD pipelines to expedite the time to delivery while maintaining the stability of agents in production environments.: Can be incorporated into CI/CD pipelines to expedite the time to delivery while maintaining the stability of agents in production environments.
  - Evidence: README.md#✨ Key features

## Technology stack

- Languages: Python, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: Faker, GitPython, Jinja2, Markdown, MarkupSafe, PyYAML, Pygments, SQLAlchemy, agent-evaluation, altair, annotated-types, attrs, aws-cdk-lib, beautifulsoup4, blinker, boto3, botocore, cachetools, certifi, charset-normalizer, click, constructs, contourpy, cycler, entrypoints, favicon, fonttools, gitdb, htbuilder, idna, jinja2, jmespath, jsonpath-ng, jsonschema, jsonschema-specifications, kiwisolver, lxml, markdown-it-py, markdownlit, matplotlib, mdurl, more-itertools, narwhals, numpy, packaging, pandas, pathlib, pillow, plotly, ply, prometheus_client, protobuf, pyarrow, pydantic, pydantic_core, pydeck, pymdown-extensions, pyparsing, python-dateutil, pytz, pyyaml, referencing, requests, rich, rpds-py, s3transfer, six, smmap, soupsieve, st-annotated-text, st-theme, streamlit, streamlit-camera-input-live, streamlit-card, streamlit-embedcode, streamlit-extras, streamlit-faker, streamlit-image-coordinates, streamlit-keyup, streamlit-toggle-switch, streamlit-vertical-slider, tenacity, toml, tornado, typing_extensions, tzdata, urllib3, validators
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/agenteval/cli.py, samples/aws_step_functions_deployment/app.py, src/agenteval/__init__.py, src/agenteval/conversation.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/agent-evaluation/blob/main/README.md
- README SHA: 48683938cddf6dad762059691cb1c6db3c6a5326
- Manifests: pyproject.toml, requirements.txt, setup.py, samples/aws_step_functions_deployment/requirements.txt, samples/streamlit_app/requirements.txt, samples/aws_step_functions_deployment/layers/agent-evaluation/requirements.txt
- Sampled source files: src/agenteval/cli.py, samples/aws_step_functions_deployment/app.py, src/agenteval/__init__.py, src/agenteval/conversation.py
- Git tree state: captured
- Evidence fingerprint: 4e5f1a5a868f532a5d1d7239997acc2c10076c914cee9242c80504a59708ab5f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
