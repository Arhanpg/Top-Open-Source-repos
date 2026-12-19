# awslabs/aws-clustered-video-streams

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-clustered-video-streams
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:22:45+00:00

## Project purpose

A clustered video stream is an AWS architecture that increases the quality and reliability of live events by providing seamless regional failover capabilities for live video steams.

## Why this project is used

A clustered video stream is an AWS architecture that increases the quality and reliability of live events by providing seamless regional failover capabilities for live video steams.  Operators can monitor the status of the clustered stream from a single pane of glass and dynamically control from which region the stream consumed by a player originates.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Python, Shell, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Click, Flask, Jinja2, MarkupSafe, PyYAML, Werkzeug, arrow, astroid, attrs, aws-lambda-builders, aws-sam-cli, aws-sam-translator, awscli, awslogs, binaryornot, boto3, botocore, certifi, chalice, chardet, chevron, colorama, cookiecutter, crhelper, dateparser, docker, docutils, enum-compat, future, idna, isort, itsdangerous, jinja2-time, jmespath, jsonschema, lazy-object-proxy, mccabe, pathvalidate, poyo, pyasn1, pylint, python-dateutil, pytz, regex, requests, rsa, s3transfer, serverlessrepo, six, termcolor, typed-ast, typing, tzlocal, urllib3, websocket-client, whichcraft, wrapt, yapf
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deployment/build-s3-dist.sh, deployment/common.sh, deployment/deploy-s3-dist.sh, deployment/run-unit-tests.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-clustered-video-streams/blob/master/README.md
- README SHA: 95b386593fcde4e367a0d5d2553518b6d9aa01d4
- Manifests: source/cfn-add-edge-lambda/requirements.txt, source/cfn-global-table/requirements.txt, source/cfn-init-clustered-video-stream/requirements.txt, source/cfn-s3copyobjects/requirements.txt, source/stale-playlist-detector/Dockerfile, source/virtualenv/requirements.txt
- Sampled source files: deployment/build-s3-dist.sh, deployment/common.sh, deployment/deploy-s3-dist.sh, deployment/run-unit-tests.sh
- Git tree state: captured
- Evidence fingerprint: 6f518c28cf18e071ee41a0a45f94dd605ad21ef7d6b579b8723e266fe7741c36

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
