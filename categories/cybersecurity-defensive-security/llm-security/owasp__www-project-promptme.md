---
repository: OWASP/www-project-promptme
url: https://github.com/OWASP/www-project-promptme
category: cybersecurity-defensive-security
subcategory: llm-security
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, requirements.txt, Apache-2.0 LICENSE and intentionally vulnerable challenge structure inspected
---

# OWASP/www-project-promptme

**GitHub:** [https://github.com/OWASP/www-project-promptme](https://github.com/OWASP/www-project-promptme)  
**Category:** Cybersecurity and defensive security / LLM application security training lab  
**Default branch:** `main`  
**Audit status:** Manual static review of the educational challenge app, Python dependencies, disclaimers and license. No vulnerable challenge was launched or tested.

## Technology stack

- **Language/runtime:** Python 3.10+.
- **Web application:** Flask 3.1.1, Flask-CORS and Flask-SQLAlchemy.
- **LLM/local model layer:** Ollama with LangChain integrations, Transformers and sentence-transformers.
- **Vector/document processing:** FAISS CPU, PyPDF and Hugging Face embedding/model packages.
- **Authentication/forms:** Flask-Bcrypt, Flask-Login and Flask-WTF dependencies.
- **License:** Apache-2.0.

## Core features

- Intentionally vulnerable LLM application designed to demonstrate OWASP Top 10 for LLM application risks.
- Provides ten hands-on CTF-style challenges, each with an objective, optional hints and a success flag.
- Uses local Ollama-hosted models; README says no external API key is required.
- Provides challenge solutions and regression tests for educational use.
- Includes a Flask web interface, model-backed interactions and document/RAG-related components.

## Why and how it is useful

PromptMe is useful as a controlled training environment for learning how weaknesses can emerge when LLMs are connected to web applications, tools and data. It gives security learners a local lab in which to examine vulnerabilities and then study the associated mitigations.

## Evidence and verification status

- [Upstream README](https://github.com/OWASP/www-project-promptme/blob/main/README.md)
- [Python requirements](https://github.com/OWASP/www-project-promptme/blob/main/requirements.txt)
- [LICENSE](https://github.com/OWASP/www-project-promptme/blob/main/LICENSE)
- [Challenge sources](https://github.com/OWASP/www-project-promptme/tree/main/challenges)
- Verified: intentionally vulnerable purpose, ten-challenge description, local Ollama requirement, dependency versions, OS support note and Apache-2.0 license.
- **Critical isolation caveat:** The project is deliberately vulnerable. Run it only in an isolated local lab/container with no production credentials or sensitive data; do not expose its service to the public internet or connect it to privileged systems.
- **Compatibility caveat:** README says macOS and Linux are supported, with Windows compatibility still in progress. Its requirements pin particular versions of Flask, Torch, Transformers and LangChain packages; validate compatibility before installation.
- Not verified: challenge completion, test results, mitigation coverage, local-model behavior, security of the lab environment or production suitability.
