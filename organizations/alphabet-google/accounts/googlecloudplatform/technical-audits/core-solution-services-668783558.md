# GoogleCloudPlatform/core-solution-services

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/core-solution-services
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:40:44+00:00

## Project purpose

This project is no longer actively developed or maintained.

## Why this project is used

This project is no longer actively developed or maintained.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, TypeScript, HCL, Shell, Go, CSS, HTML, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: PyJWT, absl-py, fastapi, firebase-admin, fireo, google-api-python-client, google-auth, google-auth-httplib2, google-auth-oauthlib, google-cloud-aiplatform, google-cloud-artifact-registry, google-cloud-bigquery, google-cloud-core, google-cloud-logging, google-cloud-secret-manager, google-crc32c, httpx, jsonschema, kubernetes, langchain, langchain-community, langchain-core, llama-index, oauth2client, packaging, prometheus_client, protobuf, pytz, redis, regex, requests, rerankers, sentence-transformers, transformers, uvicorn
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: components/authentication/src/main.py, components/frontend_react/webapp/functions/src/index.ts, components/frontend_react/webapp/src/store/index.ts, components/jobs_service/src/main.py

## Setup and usage

- Quickstart (for GENIE): To test the GenAI capabilities in Core Solution Services, we suggest you use Jupyter notebooks. There are several notebooks included in the platform (though be aware these are currently development aids and not polished).
- Quickstart (for GENIE): 1. Clone the repo locally
- Quickstart (for GENIE): 2. Create and activate a python 3.9 virtual environment in the LLM Service component.
- Quickstart (for GENIE): In the top level directory of the repo:
- Quickstart (for GENIE): cd components/llm_service
- Quickstart (for GENIE): python3 -m venv .venv
- Quickstart (for GENIE): source .venv/bin/activate
- Quickstart (for GENIE): 3. Install python requirements

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/core-solution-services/blob/main/README.md
- README SHA: e764840e3bc4fc4d5232f2b5e5c8923c0b121858
- Manifests: components/authentication/Dockerfile, components/authentication/requirements.txt, components/common/Dockerfile, components/common/requirements.txt, components/common_ml/Dockerfile, components/common_ml/requirements.txt
- Sampled source files: components/authentication/src/main.py, components/frontend_react/webapp/functions/src/index.ts, components/frontend_react/webapp/src/store/index.ts, components/jobs_service/src/main.py
- Git tree state: captured
- Evidence fingerprint: 74eb854bbbe0c7d989089afb7d603d78b8aec6980a4a864ccf73caea9dde02f5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
