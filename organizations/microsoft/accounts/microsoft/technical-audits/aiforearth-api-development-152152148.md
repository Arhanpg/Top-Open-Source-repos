# microsoft/AIforEarth-API-Development

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AIforEarth-API-Development
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:53:29+00:00

## Project purpose

These images and examples are meant to illustrate how to build containers for use in the AI for Earth API system. The following images and tags (versions/images) are available on Dockerhub:

## Why this project is used

This is an API Framework for AI models to be hosted locally or on the AI for Earth API Platform (https://github.com/microsoft/AIforEarth-API-Platform).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, R, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, Flask-RESTful, azure-identity, azure-mgmt-storage, azure-storage-blob, gunicorn, opencensus-ext-azure, opencensus-ext-flask, opencensus-ext-logging, setuptools
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Containers/base-py/ai4e_api_tools/ai4e_app_insights.py, Containers/base-py/ai4e_api_tools/ai4e_app_insights_context.py, Containers/base-py/ai4e_api_tools/ai4e_app_insights_wrapper.py, Containers/base-py/ai4e_api_tools/ai4e_service.py

## Setup and usage

- Quickstart Tutorial: This quickstart will walk you through turning a model into an API. Starting with a trained model, we will containerize it, deploy it on Azure, and expose an endpoint to call the API. We will leverage Docker containers, Azure Application Insights, Azure Container Registry, and Azure Container Instances.
- Quickstart Tutorial: We are assuming that you have a trained model that you want to expose as an API. To begin, download or clone this repository to your local machine.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AIforEarth-API-Development/blob/master/README.md
- README SHA: 7f9f6fcfc6b24a24ace7c5372f7b87a5c758bdd2
- Manifests: Containers/base-py/Dockerfile, Containers/base-py/requirements.txt, Containers/base-r/Dockerfile, Containers/base-r/requirements.txt, Containers/blob-py/Dockerfile, Containers/blob-r/Dockerfile
- Sampled source files: Containers/base-py/ai4e_api_tools/ai4e_app_insights.py, Containers/base-py/ai4e_api_tools/ai4e_app_insights_context.py, Containers/base-py/ai4e_api_tools/ai4e_app_insights_wrapper.py, Containers/base-py/ai4e_api_tools/ai4e_service.py
- Git tree state: captured
- Evidence fingerprint: 048285761a249b8090737b8824fe3e81adb60a500800fc0629e53a6a3963d220

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
