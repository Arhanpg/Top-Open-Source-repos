# GoogleCloudPlatform/dataflow-speech-redaction

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dataflow-speech-redaction
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:04:40+00:00

## Project purpose

This repository contains the Speech Redaction Framework, a collection of components and code from Google Cloud that you can use to redact sensitive information from audio files.

## Why this project is used

This repository contains the Speech Redaction Framework, a collection of components and code from Google Cloud that you can use to redact sensitive information from audio files.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @ffmpeg-installer/ffmpeg, @google-cloud/pubsub, @google-cloud/speech, @google-cloud/storage, fluent-ffmpeg, google-api-python-client
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: srf-audio-process-func/index.js, srf-redaction-func/index.js, deploy_dataflow.sh, dlp_templates/create_template.py

## Setup and usage

- Usage: To trigger the pipeline, upload an audio file (.wav or .flac) to the input bucket defined in your configuration (variable: audio_files_bucket_name in terraform.tfvars).
- Usage: Once processing is complete, the redacted audio file will appear in the output bucket (variable: redacted_audio_bucket_name in terraform.tfvars).

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dataflow-speech-redaction/blob/master/README.md
- README SHA: 345352a62a91472eea405feb831891d226503e75
- Manifests: srf-audio-process-func/package.json, srf-longrun-job-dataflow/requirements.txt, srf-redaction-func/package.json
- Sampled source files: srf-audio-process-func/index.js, srf-redaction-func/index.js, deploy_dataflow.sh, dlp_templates/create_template.py
- Git tree state: captured
- Evidence fingerprint: cfd99cc874ba26cc2ea07ac0b62c7dd04b9a1375f2ed785d3d645b260de5028d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
