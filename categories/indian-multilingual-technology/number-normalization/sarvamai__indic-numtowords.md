---
repository: sarvamai/indic-numtowords
url: https://github.com/sarvamai/indic-numtowords
category: indian-multilingual-technology
subcategory: number-normalization
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: README, pyproject.toml, setup.py and LICENSE inspected
---

# sarvamai/indic-numtowords

**GitHub:** [https://github.com/sarvamai/indic-numtowords](https://github.com/sarvamai/indic-numtowords)  
**Category:** Indian-language and multilingual technology / number normalization  
**Default branch:** `master`  
**Audit status:** Manual static review of package documentation and packaging metadata. No wheel installation or language-by-language output test was performed.

## Technology stack

- **Language/runtime:** Python 3.9+ in Poetry metadata; the legacy `setup.py` declares Python 3.6+.
- **Packaging:** Poetry Core in `pyproject.toml`, with a legacy setuptools `setup.py`.
- **Runtime dependencies:** No third-party runtime dependencies are listed in the inspected Poetry dependency section.
- **Package interfaces:** `indic_numtowords.num2words` as documented in the README.
- **License:** MIT.

## Core features

- Converts non-negative integers into words for Indian languages and English.
- Supports a target language code through the `lang` parameter.
- Supports alternative number-word forms through `variations=True`.
- Supports digit-by-digit rendering through `split=True`.
- README lists 22 language codes: Assamese, Bengali, Bodo, Dogri, English, Gujarati, Hindi, Kannada, Kashmiri, Konkani, Maithili, Malayalam, Marathi, Manipuri, Nepali, Odia, Punjabi, Sanskrit, Sindhi, Tamil, Telugu and Urdu.
- The README gives examples for Tamil number rendering, Hindi variants and Dogri digit-wise rendering.

## Why and how it is useful

The library is useful for speech and text applications that need to convert numeric values into natural-language words in Indic scripts. It can support TTS pre-processing, voice-assistant responses, spoken-form normalization, localization, accessibility and text-generation pipelines where numbers should be rendered in the user's language rather than left as digits.

## Evidence and verification status

- [Upstream README](https://github.com/sarvamai/indic-numtowords/blob/master/README.md)
- [pyproject.toml](https://github.com/sarvamai/indic-numtowords/blob/master/pyproject.toml)
- [setup.py](https://github.com/sarvamai/indic-numtowords/blob/master/setup.py)
- [LICENSE](https://github.com/sarvamai/indic-numtowords/blob/master/LICENSE)
- Verified: `num2words` interface, documented language list, optional behavior, Python metadata and MIT license.
- **Packaging caveat:** README says `pip install indic-numtowords`; the Poetry project name is `sarvam-indic-numtowords`, while the legacy setup.py declares `sarvam_indic_numtowords` and version `1.0.2.1`. Confirm the intended published distribution/package index before relying on a particular install name.
- Not verified: correctness of number morphology for every listed language, coverage of negatives/decimals/large numbers, release artifact reproducibility or current package-index availability.
