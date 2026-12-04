# industrial-edge/reference-architecture-for-industrial-ai-on-azure

- Company: Siemens
- Account: industrial-edge
- Repository: https://github.com/industrial-edge/reference-architecture-for-industrial-ai-on-azure
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:50:34+00:00

## Project purpose

Copyright (C) 2023 Siemens AG

## Why this project is used

This article presents a reference architecture to enhance the compatibility of Siemens Industrial Artificial Intelligence (Industrial AI) products with Microsoft Azure.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL, Shell, Go, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Pillow, PyYAML, azure-ai-ml, azure-common, azure-core, azure-eventhub, azure-functions, azure-identity, azure-iot-hub, azure-keyvault, azure-keyvault-secrets, azure-monitor-ingestion, azureml-core, azureml-mlflow, black, cloud.google.com/go, cloud.google.com/go/compute, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/storage, cryptography, flake8, flake8-print, github.com/Azure/azure-sdk-for-go, github.com/Azure/go-autorest, github.com/Azure/go-autorest/autorest, github.com/Azure/go-autorest/autorest/adal, github.com/Azure/go-autorest/autorest/azure/auth, github.com/Azure/go-autorest/autorest/azure/cli, github.com/Azure/go-autorest/autorest/date, github.com/Azure/go-autorest/autorest/to, github.com/Azure/go-autorest/autorest/validation, github.com/Azure/go-autorest/logger, github.com/Azure/go-autorest/tracing, github.com/agext/levenshtein, github.com/apparentlymart/go-textseg/v13, github.com/aws/aws-sdk-go, github.com/bgentry/go-netrc, github.com/boombuler/barcode, github.com/cpuguy83/go-md2man/v2, github.com/davecgh/go-spew, github.com/dimchansky/utfbom, github.com/docker/spdystream, github.com/go-errors/errors, github.com/go-logr/logr, github.com/go-sql-driver/mysql, github.com/gogo/protobuf, github.com/golang-jwt/jwt/v4, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/googleapis/gnostic, github.com/gruntwork-io/go-commons, github.com/gruntwork-io/terratest, github.com/hashicorp/errwrap, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-getter, github.com/hashicorp/go-multierror, github.com/hashicorp/go-safetemp, github.com/hashicorp/go-version, github.com/hashicorp/hcl/v2, github.com/hashicorp/terraform-json, github.com/imdario/mergo, github.com/jinzhu/copier, github.com/jmespath/go-jmespath, github.com/json-iterator/go, github.com/klauspost/compress, github.com/mattn/go-zglob, github.com/mitchellh/go-homedir, github.com/mitchellh/go-testing-interface, github.com/mitchellh/go-wordwrap, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/pmezard/go-difflib, github.com/pquerna/otp, github.com/russross/blackfriday/v2, github.com/satori/go.uuid, github.com/spf13/pflag, github.com/stretchr/testify, github.com/tmccombs/hcl2json, github.com/ulikunitz/xz, github.com/urfave/cli, github.com/zclconf/go-cty, go.opencensus.io, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/xerrors, google.golang.org/api, google.golang.org/appengine, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3, html-testRunner, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/utils, marshmallow, matplotlib, mlflow, paho-mqtt, pandas, pre-commit, psutil
- Build/package tools: Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: mlops/common/src/__init__.py, mlops/common/src/base_logger.py, mlops/common/src/data_asset_creation_utils.py, mlops/common/src/package_delivery.py

## Setup and usage

- Getting started: Following the steps described in Getting Started document, you can learn how to connect your Industrial AI Edge applications to the Azure Cloud services, and how to fulfill an MLOps workflow from ML Model creation and training to the step of Monitoring your AI Model on the shopfloor.
- Getting started: Our Getting Started document covers the steps of how to
- Getting started: - Architecture Overview
- Getting started: - Apply Azure Infrastructure
- Getting started: - Execute MLOps pipelines
- Getting started: - connect your Industrial AI Applications
- Getting started: - AI Inference Server

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/industrial-edge/reference-architecture-for-industrial-ai-on-azure/blob/main/README.md
- README SHA: 5003e7d12f0a4c01f9f42ffe2985da9134c1544a
- Manifests: .devcontainer/Dockerfile, .devcontainer/requirements.txt, mlops/requirements.txt, infrastructure/main/test/go.mod, mlops/common/environment/Dockerfile, mlops/image_classification/environment/Dockerfile
- Sampled source files: mlops/common/src/base_logger.py, mlops/common/src/data_asset_creation_utils.py, mlops/common/src/package_delivery.py
- Git tree state: captured
- Evidence fingerprint: e31719a3716767bd0829228d574e909beb4cb193003c23fe2594ce866f697076

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
