# aws-samples/amazon-bedrock-kendra-lex-chatbot

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-bedrock-kendra-lex-chatbot
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:20:45+00:00

## Project purpose

This Retrieval Augmented Generation (RAG) chatbot, written in Python, is designed to answer user prompts against specific documents by harnessing AWS Lambda, Amazon Lex, Amazon Kendra, Langchain, and a Large Language Model (LLM) hosted on Amazon Bedrock. The bot UI is hosted through Amazon Lex, and uses a Lambda invocation via fallback intents to facilitate interactions between a user and the LLM. As our retrieval source we are using Amazon Kendra, as it offers robust Natural Language Processing (NLP) indexing of text data, allowing us to retrieve results based on semantic similarity without having to worry about vector embeddings, chunking strategies, and managing external vector datastores. Data indexed by Kendra can be in various text formats such as PDF, txt, doc, and others, and can be indexed either manually, or with the help of the built in web crawler.

## Why this project is used

The repository offers a base implementation of incorporating an Amazon Bedrock based chatbot with Amazon Lex.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, langchain
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/app.py, helper.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-bedrock-kendra-lex-chatbot/blob/main/README.md
- README SHA: 8c61260f247914443a6b415112dae5ae75353151
- Manifests: lambda/Dockerfile, lambda/requirements.txt
- Sampled source files: lambda/app.py, helper.sh
- Git tree state: captured
- Evidence fingerprint: 016c23b9a2285cd792d6b4c42a7efa229287635a5987b699154f0a6bf25b8906

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
