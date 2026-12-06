# aws-samples/python-fastapi-demo-docker

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/python-fastapi-demo-docker](https://github.com/aws-samples/python-fastapi-demo-docker)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/python-fastapi-demo-docker/blob/main/README.md)
- README blob SHA: 66819b15a1461eb6773bc0990fffd6d712dffe91
- README bytes captured: 4943
- README truncated at capture limit: False
- Repository ID: 656328851
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This Python application leverages FastAPI and Pydantic to provide a high-performance API, bundled with PostgreSQL for data persistence, and is completely refactored for containerization with Docker for smooth deployments.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:53:29+00:00

### Short excerpt (up to 300 words)

> 📦 This app has 1. Clone the repository. Install Docker Install Docker See CONTRIBUTING for more

### README headings

- FastAPI Book Management Application
- About
- Prerequisites
- Installation
- Quickstart
- Documentation
- GET /
- GET /create_book
- POST /books
- GET /books
- GET /books/{book_id}
- GET /books/{book_id}/update
- POST /books/{book_id}/update
- DELETE /books/{book_id}
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About

> 📦 This app has

### Getting started and usage: Installation

> 1. Clone the repository.

### Technology and requirements: Prerequisites

> Install Docker Install Docker

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HTML | 21,386 |
| Python | 17,737 |
| Shell | 1,795 |
| Dockerfile | 900 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- server/aws-secrets/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, jinja2, psycopg2-binary, pydantic, python-multipart, sqlalchemy, starlette, uvicorn
- server/general/requirements.txt (capture: captured) — dependency clues: fastapi, jinja2, psycopg2-binary, pydantic, python-multipart, sqlalchemy, starlette, uvicorn
- server/opentelemetry/requirements.txt (capture: captured) — dependency clues: fastapi, jinja2, opentelemetry-api, opentelemetry-distro, opentelemetry-exporter-otlp, opentelemetry-instrumentation-fastapi, opentelemetry-instrumentation-sqlalchemy, opentelemetry-propagator-aws-xray, opentelemetry-sdk, opentelemetry-sdk-extension-aws, psycopg2-binary, pydantic, python-multipart, sqlalchemy, starlette, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 35
- Forks at capture: 33
- Last updated: 2026-11-28T03:43:20Z
- Last pushed: 2026-07-16T17:33:52Z
- Topics: containers, docker, docker-compose, eks, postgresql, python

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/python-fastapi-demo-docker)
- [README](https://github.com/aws-samples/python-fastapi-demo-docker/blob/main/README.md)
- [Issues](https://github.com/aws-samples/python-fastapi-demo-docker/issues)
- [Releases](https://github.com/aws-samples/python-fastapi-demo-docker/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
