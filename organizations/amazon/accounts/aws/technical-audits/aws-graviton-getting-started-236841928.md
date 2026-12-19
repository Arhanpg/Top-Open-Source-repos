# aws/aws-graviton-getting-started

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-graviton-getting-started
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:06:29+00:00

## Project purpose

This repository provides technical guidance for users and developers using Amazon EC2 instances powered by AWS Graviton processors (including the latest generation Graviton5 processors). While it calls out specific features of the Graviton processors themselves, this repository is also generally useful for anyone running code on Arm-based systems.

## Why this project is used

Technical guidance and best practices for optimizing software on modern CPUs, primarily focused on AWS Graviton Arm64 processors (Amazon EC2 instances from T4g and C6g to the latest C9g, M9g, and R9g). Covers languages, containers, performance tuning, and migrating from x86. Most of the guidance is CPU independent.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, C, C++, Dockerfile, Makefile, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: axios, boto3
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws-lambda/GravitonLambdaNumber/src/app.js, aws-lambda/PythonPrime/src/app.py, HPC/scripts-code_saturne/cs_user_parameters.c, HPC/scripts-code_saturne/install-codesaturne-gcc-mpi4.sh

## Setup and usage

- Python installation on some Linux distros: The default installation of pip on some Linux distributions is too old \(<20.3\) to install all binary wheel packages released for Graviton. To work around this, it is recommended to upgrade your pip installation using:
- Python installation on some Linux distros: sudo python3 -m pip install --upgrade pip

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-graviton-getting-started/blob/main/README.md
- README SHA: d2ab84b9b90dbb2b91c6f3dbb8e3ddd717dd0e15
- Manifests: sample-code/numerical-validation/Makefile, video-encoding/ffmpeg-build/Dockerfile, aws-lambda/GravitonLambdaNumber/src/Dockerfile, aws-lambda/GravitonLambdaNumber/src/package.json, tools/skills/cost/graviton-savings-assessment/scripts/requirements.txt
- Sampled source files: aws-lambda/GravitonLambdaNumber/src/app.js, aws-lambda/PythonPrime/src/app.py, HPC/scripts-code_saturne/cs_user_parameters.c, HPC/scripts-code_saturne/install-codesaturne-gcc-mpi4.sh
- Git tree state: captured
- Evidence fingerprint: 7308741c329a66fad7de8511b80ee6a2c7dde6bf15e27537b1fe2061cf95225f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
