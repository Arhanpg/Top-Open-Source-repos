# aws/amazon-mwaa-docker-images

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-mwaa-docker-images
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:47:38+00:00

## Project purpose

This repository contains the Docker Images that [Amazon MWAA](https://aws.amazon.com/managed-workflows-for-apache-airflow/) uses to run Airflow.

## Why this project is used

This repository contains the Docker Images that [Amazon MWAA](https://aws.amazon.com/managed-workflows-for-apache-airflow/) uses to run Airflow.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, PowerShell, Jinja, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Jinja2, MarkupSafe, apache-airflow, apache-airflow-providers-amazon, boto3-stubs, celery, diff-cover, fluent-logger, jinja2, nodeenv, pip, psycopg2, psycopg2-binary, pycurl, pydocstyle, pyright, pytest, pytest-asyncio, pytest-cov, pytest-mock, ruff, setuptools, snowballstemmer, sqlalchemy-stubs, watchtower, wheel
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: create_venvs.py, images/airflow/2.10.1/airflow_local_settings.py, images/airflow/2.10.1/bootstrap-dev/001-devonly-install-dev-tools.sh, images/airflow/2.10.1/bootstrap/01-root-firstpass/001-init.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/amazon-mwaa-docker-images/blob/main/README.md
- README SHA: 9fc5e24f569630ad809f0d7051e8057496813424
- Manifests: requirements.txt, images/airflow/2.10.1/requirements.txt, images/airflow/2.10.3/requirements.txt, images/airflow/2.11.0/requirements.txt, images/airflow/2.11.2/requirements.txt, images/airflow/2.9.2/requirements.txt
- Sampled source files: create_venvs.py, images/airflow/2.10.1/airflow_local_settings.py, images/airflow/2.10.1/bootstrap-dev/001-devonly-install-dev-tools.sh, images/airflow/2.10.1/bootstrap/01-root-firstpass/001-init.sh
- Git tree state: captured
- Evidence fingerprint: 7dafff41707ec06c298a2a3c49170370a726e873730ef1f886a60543928a3657

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
