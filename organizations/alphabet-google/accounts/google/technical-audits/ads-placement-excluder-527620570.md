# google/ads-placement-excluder

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/ads-placement-excluder
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:34:50+00:00

## Project purpose

It is manual and challenging to detect YouTube channel placements which might be spam (low performance with high cost), and exclude them from future advertising. Google Ads does not currently provide enough granularity to identify all spam channels.

## Why this project is used

It is manual and challenging to detect YouTube channel placements which might be spam (low performance with high cost), and exclude them from future advertising. Google Ads does not currently provide enough granularity to identify all spam channels.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, google-ads, google-api-python-client, google-auth, google-auth-httplib2, google-auth-oauthlib, google-cloud-bigquery, google-cloud-pubsub, google-cloud-storage, google-cloud-translate, jsonschema, numpy, pandas, pydata-google-auth
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/google_ads_accounts/main.py, src/google_ads_excluder/main.py, src/google_ads_report/main.py, src/youtube_channel/main.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/ads-placement-excluder/blob/main/README.md
- README SHA: 4f3eb2f37e00eac785f90d57ab906e9d0975abd4
- Manifests: src/google_ads_accounts/requirements.txt, src/google_ads_excluder/requirements.txt, src/google_ads_report/requirements.txt, src/youtube_channel/requirements.txt
- Sampled source files: src/google_ads_accounts/main.py, src/google_ads_excluder/main.py, src/google_ads_report/main.py, src/youtube_channel/main.py
- Git tree state: captured
- Evidence fingerprint: 55ffe0afdffb4cb2bc9df368bbe25c22d27a4cce9de5586d18a3863bdb31408f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
