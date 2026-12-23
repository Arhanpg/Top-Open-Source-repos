# GoogleCloudPlatform/cloud-foundation-fabric

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-foundation-fabric
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T08:59:15+00:00

## Project purpose

This repository provides **end-to-end blueprints** and a **suite of Terraform modules** for Google Cloud, which support different use cases:

## Why this project is used

End-to-end modular samples and landing zones toolkit for Terraform on GCP.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Smarty, Shell, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: BeautifulSoup4, PyYAML, click, cloudpickle, ghapi, google-adk, google-antigravity, google-auth, google-cloud-aiplatform, google-cloud-dlp, google-cloud-logging, google-cloud-pubsub, google-cloud-secret-manager, google-cloud-storage, google-genai, iso8601, jinja2, jsonschema, jwt, marko, openai, pydantic, pytest, pytest-xdist, pyyaml, requests, secops, tftest, yamale, yamllint, yapf
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: fast/project-templates/secops-anonymization-pipeline/source/main.py, modules/api-gateway/recipe-multi-region/function/main.py, tools/skill-eval/lib/__init__.py, tools/skill-eval/lib/agent_loop.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-foundation-fabric/blob/master/README.md
- README SHA: d16eaa16351967832226ff03577bb52619a16cb4
- Manifests: tests/requirements.txt, tools/requirements.txt, tools/skill-turn-harness/requirements.txt, fast/project-templates/secops-anonymization-pipeline/source/requirements.txt, modules/cloud-config-container/__need_fixing/squid/docker/Dockerfile, tests/modules/geap_agent_runtime/assets/src/requirements.txt
- Sampled source files: fast/project-templates/secops-anonymization-pipeline/source/main.py, modules/api-gateway/recipe-multi-region/function/main.py, tools/skill-eval/lib/__init__.py, tools/skill-eval/lib/agent_loop.py
- Git tree state: captured
- Evidence fingerprint: 333a7689f328975e99cb56dcd1c1c51e9e91b15447fbac217c8456c6be3c2942

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
