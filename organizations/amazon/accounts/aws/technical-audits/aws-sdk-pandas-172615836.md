# aws/aws-sdk-pandas

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sdk-pandas
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:18:04+00:00

## Project purpose

*Pandas on AWS*

## Why this project is used

pandas on AWS - Easy integration with Athena, Glue, Redshift, Timestream, Neptune, OpenSearch, QuickSight, Chime, CloudWatchLogs, DynamoDB, EMR, SecretManager, PostgreSQL, MySQL, SQLServer and S3 (Parquet, CSV, JSON and EXCEL).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, Shell, Dockerfile, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: IPython, aws-cdk-lib, aws-cdk.aws-glue-alpha, aws-cdk.aws-neptune-alpha, aws-cdk.aws-redshift-alpha, boto3, botocore, ipykernel, myst_parser, nbsphinx, nbsphinx-link, numpy, packaging, pandas, pandoc, pip, pyarrow, setuptools, sphinx, sphinx-autodoc-typehints, sphinx-copybutton, sphinx_bootstrap_theme, typing-extensions
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: test_infra/app.py, awswrangler/__init__.py, awswrangler/__metadata__.py, awswrangler/_arrow.py

## Setup and usage

- Quick Start: Installation command: pip install awswrangler
- Quick Start: > ⚠️ **Starting version 3.0, optional modules must be installed explicitly:**
- Quick Start: ➡️pip install 'awswrangler[redshift]'
- Quick Start: import awswrangler as wr
- Quick Start: from datetime import datetime
- Quick Start: df = pd.DataFrame({"id": [1, 2], "value": ["foo", "boo"]})

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sdk-pandas/blob/main/README.md
- README SHA: 0061e15cfb0a36625dfbbce0a736df34366b000e
- Manifests: pyproject.toml, docs/Makefile, test_infra/pyproject.toml, building/lambda/Dockerfile, docs/source/requirements.txt
- Sampled source files: test_infra/app.py, awswrangler/__init__.py, awswrangler/__metadata__.py, awswrangler/_arrow.py
- Git tree state: captured
- Evidence fingerprint: e4240ff68493cd5ba145948db1e448284334deb3f747455c6e887d21cb839190

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
