# Azure/Azure-Orbital-STAC

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Azure-Orbital-STAC
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:09:46+00:00

## Project purpose

This repository contains sample solution that demonstrate how to deploy and execute Azure Orbital STAC workload on your Azure tenant. We recommend that you read the document on Organize spaceborne geospatial data with SpatioTemporal Asset Catalog (STAC) before deploying this solution.

## Why this project is used

This repository contains sample solution that demonstrate how to deploy and execute Azure Orbital STAC workload on your Azure tenant. We recommend that you read the document on Organize spaceborne geospatial data with SpatioTemporal Asset Catalog (STAC) before deploying this solution.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Bicep, Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-servicebus, azure-storage-blob, gdal, knack, opencensus-ext-azure, psycopg, pypgstac, pystac, python_dateutil, python_dotenv, rasterio, stactools
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/azure_stac/cli/__main__.py, src/azure_stac/__init__.py, src/azure_stac/cli/__init__.py, src/azure_stac/commands/__command.py

## Setup and usage

- Getting Started: This repository contains Bicep templates and code samples to help you setup the Azure Orbital STAC solution. To get started, follow the steps in the deploy document to setup the Azure resources required to build your pipeline.
- Getting Started: Once your infrastructure is setup, use the Cataloging Sample Data document to catalog the sample data provided.
- Getting Started: Cataloged STAC Objects can be accessed through the standard STAC API Specificiation.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Azure-Orbital-STAC/blob/main/README.md
- README SHA: 054a83c92b16db2c0f26b8a3d7c6455919613494
- Manifests: Dockerfile, pyproject.toml
- Sampled source files: src/azure_stac/cli/__main__.py, src/azure_stac/cli/__init__.py, src/azure_stac/commands/__command.py
- Git tree state: captured
- Evidence fingerprint: 11d9498ef465d8a23f76675fcb1936bd35091a26d8d578dcd7195537c7941ce0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
