# awslabs/amazon-s3-find-and-forget

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-s3-find-and-forget
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:47:17+00:00

## Project purpose

Amazon S3 Find and Forget

## Why this project is used

Amazon S3 Find and Forget is a solution to handle data erasure requests from data lakes stored on Amazon S3, for example, pursuant to the European General Data Protection Regulation (GDPR)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript, CSS, Makefile, Shell, Dockerfile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/ui-components, @aws-amplify/ui-react, @openapitools/openapi-generator-cli, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, annotated-types, argcomplete, attrs, aws-amplify, aws-assume-role-lib, aws-sam-translator, black, bootstrap, boto3, botocore, build, certifi, cffi, cfgv, cfn-flip, cfn-lint, charset-normalizer, click, coverage, cramjam, crhelper, cryptography, distlib, filelock, identify, idna, iniconfig, jmespath, jschema-to-python, jsonpatch, jsonpickle, jsonpointer, jsonschema, junit-xml, mock, mpmath, mypy-extensions, networkx, nodeenv, numpy, packaging, pandas, pathspec, pbr, pip-tools, platformdirs, pluggy, pre-commit, prettier, pyarrow, pycparser, pydantic, pydantic-core, pygments, pyproject-hooks, pyrsistent, pytest, pytest-cov, python-dateutil, python-discovery, python-snappy, pytokens, pytz, pyyaml, react, react-bootstrap, react-dom, react-json-view, react-scripts, regex, requests, s3transfer, sarif-om, six, sympy, tenacity, toml, tomlkit, typing-extensions, typing-inspection, tzdata, urllib3, virtualenv, wheel, xmltodict, yq
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: frontend/src/App.js, frontend/src/components/help/index.js, frontend/src/components/pages/index.js, frontend/src/index.js

## Setup and usage

- Installation: The solution is available as an AWS CloudFormation template and should take
- Installation: about 20 to 40 minutes to deploy. See the
- Installation: deployment guide for one-click
- Installation: deployment instructions, and the cost overview guide to
- Usage: The solution provides a web user interface, and a REST API to allow you to
- Usage: integrate it in your own applications.
- Usage: See the user guide to learn how to use the solution and
- Usage: the API specification to integrate the solution with your

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-s3-find-and-forget/blob/master/README.md
- README SHA: b2fe0762d5654b44b13536533514dd91d4302490
- Manifests: Makefile, package.json, requirements.txt, frontend/package.json, backend/ecs_tasks/delete_files/Dockerfile, backend/ecs_tasks/delete_files/requirements.txt
- Sampled source files: frontend/src/App.js, frontend/src/components/help/index.js, frontend/src/components/pages/index.js, frontend/src/index.js
- Git tree state: captured
- Evidence fingerprint: e5e822404f017c8deca0a22518a93116b7ba92ec1d4cefae14c30412eed970ec

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
