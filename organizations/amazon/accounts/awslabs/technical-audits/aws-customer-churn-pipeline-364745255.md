# awslabs/aws-customer-churn-pipeline

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-customer-churn-pipeline
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:03:22+00:00

## Project purpose

_A production-focused End to End churn prediction pipeline on AWS_

## Why this project is used

An End to End Customer Churn Prediction solution using AWS services.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Amazon-DenseClus, Pillow, PyMySQL, PyNaCl, PyYAML, appdirs, asn1crypto, astroid, attrs, awswrangler, bcrypt, beautifulsoup4, black, boto3, botocore, certifi, cffi, chardet, click, cloudpickle, cryptography, cycler, distlib, distro, docker, docker-compose, dockerpty, docopt, et-xmlfile, filelock, flake8, google-pasta, idna, importlib-metadata, iniconfig, isort, jmespath, joblib, jsonschema, kiwisolver, lazy-object-proxy, llvmlite, lxml, matplotlib, mccabe, mypy, mypy-extensions, numba, numpy, openpyxl, packaging, pandas, paramiko, pathspec, pep517, pg8000, pip-tools, pluggy, protobuf, protobuf3-to-dict, py, pyarrow, pycodestyle, pycparser, pyflakes, pyinstrument, pyinstrument-cext, pylint, pyparsing, pyrsistent, pytest, python-dateutil, python-dotenv, pytz, redshift-connector, regex, requests, s3transfer, sagemaker, scikit-learn, scipy, scramp, shap, six, sklearn-pandas, slicer, smdebug, smdebug-rulesconfig, soupsieve, stepfunctions, texttable, threadpoolctl, toml, tox, tox-gh-actions, tqdm, typed-ast, typing-extensions, urllib3, virtualenv
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: delete_resources.sh, notebook/coxph/create_kernel.sh, scripts/coxph_evaluation.py, scripts/coxph_preprocessing.py

## Setup and usage

- Getting Started: 1. **Step 1** - Modify default Parameters
- Getting Started: Update the .env file in the main directory.
- Getting Started: To run with Cox proportional hazard modeling instead of binary logloss set COXPH to "positive".
- Getting Started: S3_BUCKET_NAME="{YOU_BUCKET_NAME}"
- Getting Started: REGION="{YOUR_REGION}"
- Getting Started: STACK_NAME="{YOUR_STACK_NAME}"
- Getting Started: COXPH="{negative|positive}"
- Getting Started: 2. **Step 2** - Deploy the infrastructure

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-customer-churn-pipeline/blob/main/README.md
- README SHA: 3c038103ba3d759e7c12f151c1bd994aa68eaffd
- Manifests: Makefile, pyproject.toml, requirements.txt
- Sampled source files: delete_resources.sh, notebook/coxph/create_kernel.sh, scripts/coxph_evaluation.py, scripts/coxph_preprocessing.py
- Git tree state: captured
- Evidence fingerprint: d09d58bded7e8c2eb7c0cde9d92386055873fd0decae4e36796d1d39f5a0f2a4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
