# google/ai_video_dubbing

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/ai_video_dubbing
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:47:18+00:00

## Project purpose

AI Dubbing allows you to create localized videos using the same video base and adding translations using Google AI Powered TextToSpeech API

## Why this project is used

AI Dubbing allows you to create localized videos using the same video base and adding translations using Google AI Powered TextToSpeech API

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: functions-framework, google-api-python-client, google-auth-httplib2, google-auth-oauthlib, google-cloud-pubsub, google-cloud-storage, google-cloud-texttospeech, mutagen
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cfs/generate_tts_files/main.py, src/cfs/generate_video_file/main.py

## Setup and usage

- Installation Steps:: 2. Clone the git repository
- Installation Steps:: 3. Open a text editor and configure the following installation variables in the file _“variables.tf”_
- Installation Steps:: variable "gcp\_project" {
- Installation Steps:: description = "Google Cloud Project ID where the artifacts will be deployed"
- Installation Steps:: default = "my-project"
- Installation Steps:: variable "gcp\_region" {
- Installation Steps:: description = "Google Cloud Region"
- Installation Steps:: default = "my-gcp-region"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/ai_video_dubbing/blob/main/README.md
- README SHA: 38cafef90408caf18e517b33ea549dd0b4bf4119
- Manifests: src/cfs/generate_tts_files/requirements.txt, src/cfs/generate_video_file/requirements.txt
- Sampled source files: src/cfs/generate_tts_files/main.py, src/cfs/generate_video_file/main.py
- Git tree state: captured
- Evidence fingerprint: 4db3ee592a8bc4284b039c4858084552439a96becb7c49ee2f196b55777652f3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
