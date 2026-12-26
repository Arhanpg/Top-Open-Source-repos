# GoogleCloudPlatform/data-agent-deployer

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/data-agent-deployer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T18:59:58+00:00

## Project purpose

This repository deploys **BigQuery Conversational Analytics (Gemini Data Analytics) Data Agents** from definitions kept in Git, and registers them in **Google Cloud Agent Registry** so other agents and **Gemini Enterprise** can discover them over the **Agent-to-Agent (A2A) protocol**.

## Why this project is used

This repository deploys **BigQuery Conversational Analytics (Gemini Data Analytics) Data Agents** from definitions kept in Git, and registers them in **Google Cloud Agent Registry** so other agents and **Gemini Enterprise** can discover them over the **Agent-to-Agent (A2A) protocol**.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: a2a-sdk, anyio, certifi, cffi, charset-normalizer, cryptography, google-api-core, google-auth, google-cloud-geminidataanalytics, googleapis-common-protos, grpc-google-iam-v1, grpcio, grpcio-status, h11, httpcore, httpx, idna, iniconfig, packaging, pluggy, proto-plus, protobuf, pyasn1, pyasn1-modules, pycparser, pygments, pytest, requests, typing-extensions, urllib3
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deployer/__main__.py, deployer/cli.py, deployer/__init__.py, deployer/auth.py

## Setup and usage

- 🛠️ Usage (Deploying via Cloud Build Triggers): Connect the GitHub repository to **Google Cloud Build** and create triggers under **Cloud Build > Triggers** pointing at /cloudbuild.yaml. The pipeline:
- 🛠️ Usage (Deploying via Cloud Build Triggers): 1. pulls the previous agent-deployer:latest image to use as a layer cache
- 🛠️ Usage (Deploying via Cloud Build Triggers): 2. builds the dependencies-only image (deployer/Dockerfile)
- 🛠️ Usage (Deploying via Cloud Build Triggers): 3. pushes the image (unless _PUSH_IMAGE=false), and runs the unit tests at the same time
- 🛠️ Usage (Deploying via Cloud Build Triggers): 4. runs python -m deployer --project_id=$PROJECT_ID ${_DEPLOY_ARGS}
- 🛠️ Usage (Deploying via Cloud Build Triggers): | Example Trigger Name | Config File | Substitutions | Description |
- 🛠️ Usage (Deploying via Cloud Build Triggers): | :--- | :--- | :--- | :--- |
- 🛠️ Usage (Deploying via Cloud Build Triggers): | **deploy-bq-data-agent** *(push to main)* | /cloudbuild.yaml | *None* (uses built-in $PROJECT_ID) | Creates/updates only the changed Data Agents and syncs Agent Registry (global by default). |

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/data-agent-deployer/blob/main/README.md
- README SHA: 5efb60abd39888531d543d475db8103d01273652
- Manifests: requirements.txt, deployer/Dockerfile, helper_scripts/requirements.txt
- Sampled source files: deployer/__main__.py, deployer/cli.py, deployer/__init__.py, deployer/auth.py
- Git tree state: captured
- Evidence fingerprint: c5e707eb6a5435f9b6464a0d3f8be5dce3862677b3fc04a151e072862244d5b1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
