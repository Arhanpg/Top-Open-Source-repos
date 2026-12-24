# microsoft/AzureFilesFUSE

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureFilesFUSE
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:25:07+00:00

## Project purpose

I wanted to be able to use Shared Access Signature (SAS) Tokens for connecting to file shares. Microsoft Azure Files provides CIFS/SMB mounting but, unfortunately, only mounting via Account Key is supported.

## Why this project is used

I wanted to be able to use Shared Access Signature (SAS) Tokens for connecting to file shares. Microsoft Azure Files provides CIFS/SMB mounting but, unfortunately, only mounting via Account Key is supported.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: azure, fusepy, ptvsd, python-dateutil, requests, vcrpy
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: azfilesfuse.py, test_azfilesfuse.py

## Setup and usage

- Example Usage: sudo -H -u username python3 azfilesfuse.py 'crwilcoxteststorage' 'testshare' 'se=2017-07-16T20%3A42%3A33Z&sp=rwdl&sv=2016-05-31&sr=s&sig=C/N0tRE%AlLYaKeyD' 'testmount'

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AzureFilesFUSE/blob/master/README.md
- README SHA: 92a95651da867b1288fb81e500782c318498cd0e
- Manifests: requirements.txt
- Sampled source files: azfilesfuse.py, test_azfilesfuse.py
- Git tree state: captured
- Evidence fingerprint: 0d02e4212da5e8b92e8758fab992b0d7aa1c70ebcb43f560151a83e49829184c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
