# SAP/cloud-sdk-python

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cloud-sdk-python
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:32:32+00:00

## Project purpose

This SDK provides consistent interfaces for interacting with foundational services such as object storage, destination management, audit logging, data anonymization, data privacy integration, telemetry, and secure credential handling.

## Why this project is used

The SAP Cloud SDK for Python is the official Python client for SAP BTP services. It simplifies consuming SAP Cloud services through modular interfaces that handle authentication, secrets management, and configuration. Letting developers focus on building applications and agents quickly and easily.

## Core features

- **Agent Decorators**: **Agent Decorators**
  - Evidence: README.md#Key Features
- **Agent Gateway**: **Agent Gateway**
  - Evidence: README.md#Key Features
- **Agent Memory**: **Agent Memory**
  - Evidence: README.md#Key Features
- **AI Core Integration**: **AI Core Integration**
  - Evidence: README.md#Key Features
- **Audit Log Service**: **Audit Log Service**
  - Evidence: README.md#Key Features
- **Audit Log NG**: **Audit Log NG**
  - Evidence: README.md#Key Features
- **Destination Service**: **Destination Service**
  - Evidence: README.md#Key Features
- **Document Management Service**: **Document Management Service**
  - Evidence: README.md#Key Features
- **Extensibility**: **Extensibility**
  - Evidence: README.md#Key Features
- **IAS (Identity and Access Service)**: **IAS (Identity and Access Service)**
  - Evidence: README.md#Key Features
- **ObjectStore Service**: **ObjectStore Service**
  - Evidence: README.md#Key Features
- **Secret Resolver**: **Secret Resolver**
  - Evidence: README.md#Key Features
- **Telemetry & Observability**: **Telemetry & Observability**
  - Evidence: README.md#Key Features
- **Data Anonymization Service**: **Data Anonymization Service**
  - Evidence: README.md#Key Features
- **Data Privacy Integration Service**: **Data Privacy Integration Service**
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, Gherkin, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: PyJWT, cachetools, cloudevents, cryptography, grpcio, hatchling, httpx, mcp, minio, opentelemetry-api, opentelemetry-exporter-otlp-proto-grpc, opentelemetry-exporter-otlp-proto-http, opentelemetry-instrumentation-aiohttp-client, opentelemetry-instrumentation-django, opentelemetry-instrumentation-fastapi, opentelemetry-instrumentation-flask, opentelemetry-instrumentation-grpc, opentelemetry-instrumentation-httpx, opentelemetry-instrumentation-langchain, opentelemetry-instrumentation-logging, opentelemetry-instrumentation-requests, opentelemetry-instrumentation-sqlalchemy, opentelemetry-instrumentation-starlette, opentelemetry-sdk, protobuf, protovalidate, pydantic, python-odata, requests, requests-oauthlib, setuptools, traceloop-sdk
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/buf/__init__.py, src/buf/validate/__init__.py, src/sap_cloud_sdk/__init__.py, src/sap_cloud_sdk/adms/__init__.py

## Setup and usage

- Usage Guides: Each module has comprehensive usage guides:
- Usage Guides: - Data Privacy Integration

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/cloud-sdk-python/blob/main/README.md
- README SHA: 930024f988f24fd5f55c47352d5b9f2e16a09051
- Manifests: Makefile, pyproject.toml
- Sampled source files: src/sap_cloud_sdk/__init__.py, src/sap_cloud_sdk/adms/__init__.py
- Git tree state: captured
- Evidence fingerprint: 37a966c890723d99cd5d132e0c6e036e8833bb2c68cc908bb58ca8cbfa0289dd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
