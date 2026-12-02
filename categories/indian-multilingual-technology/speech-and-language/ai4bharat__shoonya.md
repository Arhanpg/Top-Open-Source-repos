---
repository: AI4Bharat/Shoonya
url: https://github.com/AI4Bharat/Shoonya
category: indian-multilingual-technology
subcategory: speech-and-language
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: Root README, LICENSE, submodule declarations, backend requirements and frontend package.json inspected
---

# AI4Bharat/Shoonya

**GitHub:** [https://github.com/AI4Bharat/Shoonya](https://github.com/AI4Bharat/Shoonya)  
**Category:** Indian-language and multilingual technology / annotation and language resources  
**Default branch:** `master`  
**Audit status:** Manual static review of the root project and linked backend/frontend submodules. No deployment or annotation workload was executed.

## Technology stack

- **Backend:** Python 3.7-era Django 3.2.14, Django REST Framework 3.13.1, Celery 5.2.2, Redis, PostgreSQL drivers, Label Studio 1.6, Indic NLP Library, Google Cloud and Azure storage/translation/vision integrations.
- **Frontend:** React 18.1, Create React App / React Scripts 5, Redux 4 / React Redux 8, Material UI 4/5, Axios, Label Studio frontend package, Chart.js, Quill and WaveSurfer.js.
- **Operations:** Docker Compose configurations for local, development and production setups; Celery workers and Redis are part of the documented backend workflow.
- **Architecture:** Root repository composes `Shoonya-Backend` and `Shoonya-Frontend` as Git submodules.
- **Dependency evidence:** Backend `backend/deploy/requirements.txt`, frontend `package.json`, root `.gitmodules` and README setup steps were inspected.

## Core features

- Open-source platform for large-scale annotation and labelling of data for under-represented Indian languages.
- README describes multiple data types and labelling tasks, including parallel datasets, OCR, ASR and TTS.
- Provides annotator/transcriptionist workflows intended to collect, curate and validate language resources.
- Backend documentation describes container-based and local service setup; Celery and Redis are used for background processing.
- Frontend includes Label Studio-related dependencies and Indic transliteration support, alongside data and media-oriented UI libraries.

## Why and how it is useful

Shoonya is useful as a data-operations layer for teams building Indic-language datasets. It can support annotation and curation workflows that feed downstream ASR, OCR, TTS, translation and NLP systems. It is not itself an ASR/TTS model; its value is the tooling around people, tasks, labels and structured language data.

## Evidence and verification status

- [Root README](https://github.com/AI4Bharat/Shoonya/blob/master/README.md)
- [Root LICENSE](https://github.com/AI4Bharat/Shoonya/blob/master/LICENSE)
- [Submodule declarations](https://github.com/AI4Bharat/Shoonya/blob/master/.gitmodules)
- [Backend README](https://github.com/AI4Bharat/Shoonya-Backend/blob/master/README.md)
- [Backend requirements](https://github.com/AI4Bharat/Shoonya-Backend/blob/master/backend/deploy/requirements.txt)
- [Frontend README](https://github.com/AI4Bharat/Shoonya-Frontend/blob/master/README.md)
- [Frontend package.json](https://github.com/AI4Bharat/Shoonya-Frontend/blob/master/package.json)
- **License:** Root repository LICENSE is MIT. Verify submodule, dataset and third-party model terms separately before redistributing any data or model artifacts.
- **Maintenance/compatibility caution:** The backend README and pinned dependencies describe a Python 3.7-era application stack. Do not assume compatibility with current Python/Django versions without a controlled migration/test.
- Not verified: deployment, tests, annotator throughput, current cloud-service compatibility, language coverage beyond what the project documents, security review or production readiness.
