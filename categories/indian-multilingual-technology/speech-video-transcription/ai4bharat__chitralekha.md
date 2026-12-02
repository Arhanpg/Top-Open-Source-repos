---
repository: AI4Bharat/Chitralekha
url: https://github.com/AI4Bharat/Chitralekha
category: indian-multilingual-technology
subcategory: speech-video-transcription
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: Root README, LICENSE, submodule declarations, and linked frontend/backend README plus dependency manifests inspected
---

# AI4Bharat/Chitralekha

**GitHub:** [https://github.com/AI4Bharat/Chitralekha](https://github.com/AI4Bharat/Chitralekha)  
**Category:** Indian-language and multilingual technology / speech-video transcription  
**Default branch:** `master`  
**Audit status:** Manual static review of the root repository and its declared frontend/backend submodules. No deployment or end-to-end video processing run was performed.

## Technology stack

- **Backend:** Python 3.7+ as stated in the backend README; Django 4.1.5, Django REST Framework 3.13.1, Celery 5.2.7, Redis 4.5.1, Gunicorn, PostgreSQL adapter, yt-dlp, MoviePy, Pydub, SoundFile, Pandas, Sentence Transformers and cloud storage clients.
- **Frontend:** React 18.2, Create React App / `react-scripts` 5, Redux 4 / React Redux 8, Material UI 5, React Router 6, Axios, React Player, Chart.js and the Indic transliteration/transcription package.
- **Repository architecture:** The root `Chitralekha` repository is an orchestrator containing Git submodules: `Chitralekha-Backend` and `Chitralekha-Frontend`.
- **Dependency evidence:** Backend `backend/deploy/requirements.txt` and frontend `package.json` were inspected; the root `.gitmodules` file identifies the submodule repositories.

## Core features

- Video transcreation/localization across Indic languages using ASR for transcription, NMT for translation and TTS for voice-over.
- Imports video from YouTube or local sources, with optional existing subtitles/captions.
- Supports transcription from models, source captions, custom subtitle files or manually entered text.
- Produces timestamped transcription cards that can be edited.
- Supports translation using IndicTrans; the README describes English plus 12 Indian languages.
- Supports transliteration-based editing using IndicXlit, including Roman-character editing of source and target text.
- Generates timestamped TTS voice-over audio for translated subtitle segments.
- **Explicit limitation:** the root README says voice-over currently supports single-speaker videos; multi-speaker support was described as under development.

## Why and how it is useful

Chitralekha provides an end-to-end human-in-the-loop workflow for turning video content into localized subtitles and voice-over, helping transcriptionists and translators make material accessible in Indian languages. It is useful as a reference architecture for video localization tools, subtitle editing interfaces, ASR/NMT/TTS orchestration, and YouTube-to-localized-content workflows. The stated language counts and single-speaker limit matter when assessing whether it fits a particular production pipeline.

## Evidence and verification status

- [Root README](https://github.com/AI4Bharat/Chitralekha/blob/master/README.md)
- [Root LICENSE](https://github.com/AI4Bharat/Chitralekha/blob/master/LICENSE)
- [Submodule declarations](https://github.com/AI4Bharat/Chitralekha/blob/master/.gitmodules)
- [Backend README](https://github.com/AI4Bharat/Chitralekha-Backend/blob/master/README.md)
- [Backend requirements](https://github.com/AI4Bharat/Chitralekha-Backend/blob/master/backend/deploy/requirements.txt)
- [Frontend README](https://github.com/AI4Bharat/Chitralekha-Frontend/blob/master/README.md)
- [Frontend package.json](https://github.com/AI4Bharat/Chitralekha-Frontend/blob/master/package.json)
- **License:** Root repository LICENSE is MIT. The frontend and backend submodules have their own repository-level license files; the root MIT statement should not be treated as a blanket statement about third-party models or datasets.
- Not verified: full language-by-language model coverage, current status of external ASR/NMT/TTS model endpoints, multi-speaker support, installation, production deployment, security posture or video-processing quality.
