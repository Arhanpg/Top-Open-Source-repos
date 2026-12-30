# google/consent-based-conversion-adjustments

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/consent-based-conversion-adjustments
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:14:39+00:00

## Project purpose

Given regulatory requirements, customers have the choice to accept or decline third-party cookies. For those who opt-out of third-party cookie tracking (hereafter, non-consenting customers), data on their conversions on an advertiser's website cannot be shared with Smart Bidding. This potential data loss can lead to worse bidding performance, or drifts in the bidding behaviour away from the advertiser's initial goals.

## Why this project is used

Code to statistically up-weight conversion values of consenting customers to feed up to 100% of the factual conversion values back into Google Ads.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: ., google-api-python-client, google-cloud-bigquery, google-cloud-storage
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cloud_function/main.py, cloud_function/main_test.py, cocoa/__init__.py, cocoa/nearest_consented_customers.py

## Setup and usage

- Installation: > Note: This solution requires 3.6 <= Python < 3.9 as Beam does not currently
- Installation: > support Python 3.9.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/consent-based-conversion-adjustments/blob/main/README.md
- README SHA: c14177885f56b853d7f1b4147db7547d4648c770
- Manifests: requirements.txt, setup.py, cloud_function/requirements.txt
- Sampled source files: cloud_function/main.py, cloud_function/main_test.py, cocoa/__init__.py, cocoa/nearest_consented_customers.py
- Git tree state: captured
- Evidence fingerprint: 94598682e9f0474948c41c7d790f522020ef65c42f790d1bc988a5aef4daeb45

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
