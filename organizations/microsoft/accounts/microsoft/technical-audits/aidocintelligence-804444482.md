# microsoft/AIDocIntelligence

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AIDocIntelligence
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:13:14+00:00

## Project purpose

The use of Azure Document Intelligence and its pre-built models is a well-established method to crack unstructured documents. Nevertheless, there are always documents that it is unable to perform reilable extraction with. This process attempts to extract required data points for an invoice. If those elements are not found then we fall back to other means.

## Why this project is used

AI Document Intelligence is an AI service that applies advanced machine learning to extract text, key-value pairs, tables, and structures from documents automatically and accurately

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-ai-documentintelligence, azure-functions, azure-monitor-opentelemetry, azure-storage-blob, fuzzywuzzy, openai, pandas, pillow, pymupdf, python-Levenshtein, python-dotenv, requests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: analyze_results.py, companylookup.py, docintelligence.py, function_app.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AIDocIntelligence/blob/main/README.md
- README SHA: 9d37cef7b16fdfa4717c0f9966048c667f5c9d58
- Manifests: requirements.txt
- Sampled source files: analyze_results.py, companylookup.py, docintelligence.py, function_app.py
- Git tree state: captured
- Evidence fingerprint: ed548e377c69be8d0be61b0bad92e551166eb31c63d0e403e022779d50eec3dd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
