---
repository: microsoft/pyrit
url: https://github.com/microsoft/PyRIT
category: cybersecurity-defensive-security
subcategory: ai-red-teaming
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, MIT LICENSE and third-party notices inspected
---

# microsoft/PyRIT

**GitHub:** [https://github.com/microsoft/PyRIT](https://github.com/microsoft/PyRIT)  
**Category:** Cybersecurity and defensive security / generative-AI red teaming  
**Default branch:** `main`  
**Audit status:** Manual static review of the red-team toolkit, Python package metadata and license notices. No target model, scanner campaign or multi-turn assessment was executed.

## Technology stack

- **Language/runtime:** Python 3.11 to below 3.16; package version 1.3.0.dev0 in the inspected manifest.
- **Core libraries:** Python, Pydantic, SQLAlchemy, FastAPI, Transformers, datasets, OpenTelemetry and MCP dependencies.
- **Model/provider targets:** README lists OpenAI, Azure OpenAI, Anthropic, Google Gemini/Vertex, AWS Bedrock, Hugging Face, Ollama, Groq, OpenRouter, Cohere and other integrations.
- **User interfaces:** Command-line scanner, CoPyRIT browser GUI and an extensible Python framework.
- **License:** MIT for PyRIT code; the project separately records Apache-2.0 and other third-party/component notices.

## Core features

- Provides repeatable automated assessments of generative-AI systems through a CLI scanner.
- Supports adaptive, multi-turn testing and human-led red-team workflows.
- Offers reusable prompt targets, converters, datasets, scorers and orchestrators for composing assessments.
- Supports a graphical interface for exploring targets and reviewing findings.
- Includes provider-specific integrations and configurable storage/reporting workflows.
- Supports assessment of model robustness, application safety and security controls, as documented by the project.

## Why and how it is useful

PyRIT is useful for AI security teams that need a structured way to assess model/application behavior, compose repeatable evaluation workflows and retain evidence. It provides reusable red-team components rather than a single fixed benchmark or a guarantee that an application is secure.

## Evidence and verification status

- [Upstream README](https://github.com/microsoft/PyRIT/blob/main/README.md)
- [Package metadata](https://github.com/microsoft/PyRIT/blob/main/pyproject.toml)
- [LICENSE](https://github.com/microsoft/PyRIT/blob/main/LICENSE)
- [Third-party notices](https://github.com/microsoft/PyRIT/blob/main/THIRD_PARTY_NOTICES.txt)
- Verified: package version/status classifier, Python range, CLI/GUI/framework surfaces, listed provider categories and MIT code license.
- **Maturity caveat:** The inspected package manifest identifies the current source as an alpha development version (`1.3.0.dev0`). Match documentation and APIs to the installed release rather than assuming the latest development branch is a stable release.
- **Authorization caveat:** Use PyRIT only to test models, endpoints and applications where you have authorization. Provider terms, account limits and data handling remain applicable.
- **License caveat:** The root MIT license does not replace the separate licenses/notices for bundled or third-party components.
- Not verified: attack coverage, model rankings, false-positive rates, provider compatibility, test repeatability or security of any assessed application.
