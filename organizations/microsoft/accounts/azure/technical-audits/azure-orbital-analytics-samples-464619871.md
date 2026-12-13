# Azure/Azure-Orbital-Analytics-Samples

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Azure-Orbital-Analytics-Samples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:07:14+00:00

## Project purpose

This repository contains sample solution that demonstrates how to deploy and execute Geospatial Analysis using Azure Synapse Analytics workload on your Azure tenant. We recommend that you read the document on "Geospatial Analysis using Azure Synapse Analytics" before deploying this solution.

## Why this project is used

Sample solution that demonstrates how to deploy and analyze spaceborne data using Azure Synapse Analytics

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Bicep, Shell, Dockerfile, ASL
- Frameworks/libraries: Unknown / not established
- Dependency names: MarkupSafe, flask, mscviplib, numpy, pillow, protobuf, tensorflow
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/aimodels/custom_vision_object_detection_offline/container/src/app.py, src/transforms/spark-jobs/copy_noop/src/main.py, src/transforms/spark-jobs/customvision_transform/src/main.py, src/transforms/spark-jobs/pool_geolocation/src/main.py

## Setup and usage

- Getting Started: Start by following the README.md to setup the Azure resources required to execute the pipeline.
- Getting Started: This solution uses the Custom Vision Model as a sample AI model to demonstrate end-to-end Azure Synapse workflow for geospatial analysis. In this sample solution, the AI model detects swimming pools for a given geospatial data.
- Getting Started: You can use this solution to integrate other AI models. Each AI Model requires their input geospatial data to be in a specific format. When adapting this solution for a different AI Model, make sure the geospatial data transform steps are modified to adapt to the individual AI Model's needs.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Azure-Orbital-Analytics-Samples/blob/main/README.md
- README SHA: 0486cd91245966b7779ad530581b5df88a446138
- Manifests: src/aimodels/custom_vision_object_detection_offline/container/Dockerfile, src/aimodels/custom_vision_object_detection_offline/container/src/requirements.txt
- Sampled source files: src/aimodels/custom_vision_object_detection_offline/container/src/app.py, src/transforms/spark-jobs/copy_noop/src/main.py, src/transforms/spark-jobs/customvision_transform/src/main.py, src/transforms/spark-jobs/pool_geolocation/src/main.py
- Git tree state: captured
- Evidence fingerprint: 271ab8fdcd941961637ad40a2b02fbb6bd175a8c241c24199802a3ae8ade4c30

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
