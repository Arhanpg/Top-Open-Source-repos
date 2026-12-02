---
repository: AI4Bharat/Anudesh
url: https://github.com/AI4Bharat/Anudesh
category: indian-multilingual-technology
subcategory: education-and-language-learning
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: Root README, LICENSE, submodule declarations, backend requirements and frontend package.json inspected
---

# AI4Bharat/Anudesh

**GitHub:** [https://github.com/AI4Bharat/Anudesh](https://github.com/AI4Bharat/Anudesh)  
**Category:** Indian-language and multilingual technology / LLM data annotation  
**Default branch:** `master`  
**Audit status:** Manual static review of the root repository and linked backend/frontend submodules. No application deployment or annotation session was run.

## Technology stack

- **Backend:** Python 3.7-era Django 3.2.14, Django REST Framework 3.13.1, Celery 5.2.2, Redis, RQ, PostgreSQL drivers, Label Studio 1.6, Indic NLP Library, Google Cloud services and Azure Blob Storage.
- **Frontend:** Next.js 14, React 18, Redux Toolkit, React Redux, Material UI, Firebase client SDK, Tailwind CSS, Axios, Quill and Playwright test tooling.
- **Operations:** Docker Compose, Gunicorn, Nginx, Celery and Redis are documented in the backend submodule.
- **Architecture:** Root repository references separate `Anudesh-backend` and `Anudesh-frontend` repositories through Git submodules.
- **Dependency evidence:** Backend `backend/deploy/requirements.txt`, frontend `package.json`, root `.gitmodules` and setup READMEs were inspected.

## Core features

- Open-source platform for annotating and labelling large-language-model data at scale.
- Focuses on strengthening data resources for under-represented languages in India.
- Includes a Django REST backend with background-task and storage integrations.
- Provides a Next.js/React frontend for annotation workflows; the frontend dependency list includes Indic transliteration/transcription support.
- Setup documentation describes Docker Compose deployment, database migrations, environment configuration and a local frontend development server.

## Why and how it is useful

Anudesh is useful for building human-curated instruction and language-data pipelines for Indic LLM development. It can sit between raw text/task examples and model training or evaluation by providing a platform to annotate, review and structure examples. It should be assessed as an annotation platform, not as an LLM or language model itself.

## Evidence and verification status

- [Root README](https://github.com/AI4Bharat/Anudesh/blob/master/README.md)
- [Root LICENSE](https://github.com/AI4Bharat/Anudesh/blob/master/LICENSE)
- [Submodule declarations](https://github.com/AI4Bharat/Anudesh/blob/master/.gitmodules)
- [Backend README](https://github.com/AI4Bharat/Anudesh-backend/blob/master/README.md)
- [Backend requirements](https://github.com/AI4Bharat/Anudesh-backend/blob/master/backend/deploy/requirements.txt)
- [Frontend README](https://github.com/AI4Bharat/Anudesh-frontend/blob/main/README.md)
- [Frontend package.json](https://github.com/AI4Bharat/Anudesh-frontend/blob/main/package.json)
- **License:** Root repository LICENSE is MIT. Confirm submodule and any third-party dataset/model terms independently before reuse.
- **Maintenance/compatibility caution:** Backend pinned dependencies document a Python 3.7/Django 3.2 generation stack. Modernization and vulnerability review are needed before production use; this review did not perform either.
- Not verified: current live service state, deployment, tests, annotation quality, throughput, security posture or production readiness.
