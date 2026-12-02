---
repository: anoopkunchukuttan/indic_nlp_library
url: https://github.com/anoopkunchukuttan/indic_nlp_library
category: indian-multilingual-technology
subcategory: nlp-libraries
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: README, setup.py, requirements.txt and LICENSE statement inspected
---

# anoopkunchukuttan/indic_nlp_library

**GitHub:** [https://github.com/anoopkunchukuttan/indic_nlp_library](https://github.com/anoopkunchukuttan/indic_nlp_library)  
**Category:** Indian-language and multilingual technology / NLP libraries  
**Default branch:** `master`  
**Audit status:** Manual static review of project documentation and Python packaging metadata. No package installation or language-resource download was performed.

## Technology stack

- **Language/runtime:** Python 3; `setup.py` declares Python 3.5+.
- **Packaging:** Setuptools, requirements.txt and pip package `indic-nlp-library`.
- **Declared dependencies:** Morfessor, NumPy, Pandas, Sphinx and Sphinx RTD theme.
- **External resources:** The separate `anoopkunchukuttan/indic_nlp_resources` repository is required for some modules; users must configure `INDIC_RESOURCES_PATH`.
- **Optional dependency:** UrduHack is required only for Urdu normalization, according to the README.
- **License:** MIT.

## Core features

- Text normalization for Indian-language text.
- Script metadata and script information utilities.
- Word tokenization and detokenization.
- Sentence splitting, word segmentation and syllabification.
- Script conversion, romanization and indicization.
- Python API and a unified command-line interface for common operations.
- The repository points users to separate downloadable language resources.

## Why and how it is useful

Indic NLP Library is useful as a foundational preprocessing layer for Indic NLP applications: tokenization, normalization, script handling and segmentation can be shared across ASR post-processing, translation, search, text analytics and NLP pipelines. It is especially helpful when working with multiple Brahmi-derived scripts and common language-processing primitives.

## Evidence and verification status

- [Upstream README](https://github.com/anoopkunchukuttan/indic_nlp_library/blob/master/README.md)
- [setup.py](https://github.com/anoopkunchukuttan/indic_nlp_library/blob/master/setup.py)
- [requirements.txt](https://github.com/anoopkunchukuttan/indic_nlp_library/blob/master/requirements.txt)
- [LICENSE](https://github.com/anoopkunchukuttan/indic_nlp_library/blob/master/LICENSE)
- Verified: feature list, package metadata, dependency declarations, external resource configuration and MIT license.
- **Lifecycle warning:** README explicitly says the older Shatanuvadak translation and BrahmiNet transliteration APIs are no longer supported, directing users to newer IndicTrans and IndicXlit projects instead. Do not rely on those retired APIs.
- Not verified: current release cadence, full language/module coverage, quality of the separate resource bundle, tests or compatibility with the latest Python ecosystem.
