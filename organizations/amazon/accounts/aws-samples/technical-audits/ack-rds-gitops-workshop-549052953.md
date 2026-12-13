# aws-samples/ack-rds-gitops-workshop

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/ack-rds-gitops-workshop
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T15:24:11+00:00

## Project purpose

In this workshop, learn to deploy a continuous integration and delivery (CI/CD) workflow using GitOps and the AWS Controllers for Kubernetes (ACK) service controller for Amazon RDS on Amazon EKS to create and manage Amazon Aurora Serverless v2 databases effectively. GitOps relies on Git as the single source of truth for declaratively managing containerized infrastructure and application components. With Git at the center of CI/CD pipelines, developers can automate and simplify application deployments and operations to Kubernetes. You must bring your laptop to participate.

## Why this project is used

In this workshop, learn to deploy a continuous integration and delivery (CI/CD) workflow using GitOps and the AWS Controllers for Kubernetes (ACK) service controller for Amazon RDS on Amazon EKS to create and manage Amazon Aurora Serverless v2 databases effectively. GitOps relies on Git as the single source of truth for declaratively managing containerized infrastructure and application components. With Git at the center of CI/CD pipelines, developers can automate and simplify application deployments and operations to Kubernetes. You must bring your laptop to participate.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, PLpgSQL, HTML, Shell, Makefile, Dockerfile, CSS, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, Flask-Cors, Jinja2, MarkupSafe, Werkzeug, certifi, chardet, click, email_validator, flask-images, flask-restful, flask_session, flask_wtf, gunicorn, idna, itsdangerous, json-logging, jsonify, msgpack, psycopg2, python-memcached, redis-py-cluster, requests, six, urllib3
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: apps/src/kart/app.py, apps/src/order/app.py, apps/src/product/app.py, apps/src/user/app.py

## Setup and usage

- Getting started: For this example we assume a scenario with two clusters: dev and production. The end goal is to leverage Flux and Kustomize to manage both clusters while minimizing duplicated declarations.
- Getting started: We will configure Flux to install, set up Amazon Aurora Serverless v2, Amazon MemoryDB for Redis and a retail application using Flux Source Controllers AWS CodeCommit source control repository, Helm Repository, and Helm Charts custom resources. Flux will monitor the AWS CodeCommit and Helm repository, and it will automatically upgrade the retail ap

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/ack-rds-gitops-workshop/blob/main/README.md
- README SHA: dca2c33c35d9e3743c8eafd92c60e5af86d88216
- Manifests: apps/src/Makefile, apps/src/kart/Dockerfile, apps/src/kart/Makefile, apps/src/kart/requirements.txt, apps/src/order/Dockerfile, apps/src/order/Makefile
- Sampled source files: apps/src/kart/app.py, apps/src/order/app.py, apps/src/product/app.py, apps/src/user/app.py
- Git tree state: captured
- Evidence fingerprint: b5313e49ff81834e8b8b4e2d1e016be25c8df7e3e86b12134b33c80aefbfa098

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
