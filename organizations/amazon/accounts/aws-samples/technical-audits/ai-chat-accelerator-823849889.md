# aws-samples/ai-chat-accelerator

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/ai-chat-accelerator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:47:01+00:00

## Project purpose

Get up and running quickly with an AI chat application on AWS that provides a foundation to build upon.

## Why this project is used

Get up and running quickly with an AI chat application on AWS that provides a foundation to build upon.

## Core features

- Deployable in under 15 minutes (instructions below): Deployable in under 15 minutes (instructions below)
  - Evidence: README.md#Key Features
- Ask questions and get answers: Ask questions and get answers
  - Evidence: README.md#Key Features
- Implements an AI chat bot using Retrieval Augmented Generation (RAG): Implements an AI chat bot using Retrieval Augmented Generation (RAG)
  - Evidence: README.md#Key Features
- Follow up questions get reworded using an LLM, so users can refer back to context in previous questions: Follow up questions get reworded using an LLM, so users can refer back to context in previous questions
  - Evidence: README.md#Key Features
- See conversation history and select to see past converations: See conversation history and select to see past converations
  - Evidence: README.md#Key Features
- LLM request/response payloads get logged to an S3 bucket in JSON format (for analysis and testing): LLM request/response payloads get logged to an S3 bucket in JSON format (for analysis and testing)
  - Evidence: README.md#Key Features
- Built-in auto scaling architecture (see docs below): Built-in auto scaling architecture (see docs below)
  - Evidence: README.md#Key Features
- OpenTelemetry tracing support using AWS X-Ray: OpenTelemetry tracing support using AWS X-Ray
  - Evidence: README.md#Key Features

## Technology stack

- Languages: HCL, Python, HTML, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, aws-opentelemetry-distro, boto3, gunicorn, markdown, opentelemetry-instrumentation-psycopg, psycopg
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py, bedrock_kb.py, claude3_haiku_v1.py, database.py

## Setup and usage

- Usage: Follow the 6 step process below for deploying this solution into your AWS account.
- Usage: 1. Setup/Install prerequisites
- Usage: 2. Deploy cloud infrastructure
- Usage: 3. Deploy application code
- Usage: 4. Upload your documents to the generated S3 bucket
- Usage: 5. Trigger the Bedrock Knowledge Base sync
- Usage: 6. Start chatting with your documents in the app

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/ai-chat-accelerator/blob/main/README.md
- README SHA: b5ca26a591b65ca64d50e48f9d498e817fcbf984
- Manifests: Dockerfile, Makefile, requirements.txt, iac/Makefile
- Sampled source files: main.py, bedrock_kb.py, claude3_haiku_v1.py, database.py
- Git tree state: captured
- Evidence fingerprint: c66930325492e8950d3ca33efbaaecbed8590b6f65f21a2d153923b2cbd4590d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
