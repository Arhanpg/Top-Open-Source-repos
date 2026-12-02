---
repository: AI4Bharat/indicnlp_catalog
url: https://github.com/AI4Bharat/indicnlp_catalog
category: indian-multilingual-technology
subcategory: language-resource-catalogues
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README and Jekyll site configuration inspected; this is a catalogue, not an executable NLP library
---

# AI4Bharat/indicnlp_catalog

**GitHub:** [https://github.com/AI4Bharat/indicnlp_catalog](https://github.com/AI4Bharat/indicnlp_catalog)  
**Category:** Indian-language and multilingual technology / language-resource catalogues  
**Default branch:** `master`  
**Audit status:** Manual static review of the complete README catalogue structure and `_config.yml`. No package build or resource link-by-link validation was performed.

## Technology stack

- **Project type:** Curated, collaborative catalogue of Indic-language NLP resources; it is not a model runtime or installable NLP library.
- **Publishing:** Jekyll static-site configuration using `jekyll-theme-hacker` in `_config.yml`.
- **Content format:** Markdown resource index with external links to datasets, models, corpora, libraries, tools, benchmarks and standards.
- **Runtime dependencies:** No Python/Node application runtime or package manifest is declared in the repository root inspected for this review.

## Core features

- Collects links and descriptions for Indic NLP datasets, models and related resources across languages of the Indian subcontinent.
- Organizes resources into areas including language-processing libraries/tools, evaluation benchmarks, standards, monolingual and parallel corpora, language identification, lexical resources, NER, MT evaluation, transliteration corpora, sentiment, QA, speech models/corpora and OCR/multimodal corpora.
- Highlights large resource families such as IndicCorp, Samanantar, Naamapadam, HiNER, Aksharantar and FLORES-200, with links and context in the catalogue.
- Invites community contributions through issues and pull requests, with a suggested short description and source link for each proposed resource.
- Explicitly acknowledges that known resources remain unclassified or absent from the catalogue.

## Why and how it is useful

This repository is useful as a discovery and research starting point when assembling an Indic-language NLP stack or surveying available datasets, pretrained models, evaluation benchmarks and language-specific tools. It helps researchers find resources across many tasks and less-resourced languages before choosing individual projects for deeper technical and license review. It should not be treated as proof that every linked resource is maintained, accessible, complete or commercially usable.

## Evidence and verification status

- [Upstream README](https://github.com/AI4Bharat/indicnlp_catalog/blob/master/README.md)
- [Jekyll configuration](https://github.com/AI4Bharat/indicnlp_catalog/blob/master/_config.yml)
- Verified: project purpose, contribution model, taxonomy headings, featured resource descriptions and Jekyll theme.
- **License:** No root LICENSE file appeared in the repository root listing examined for this review. Treat the catalogue's own license as unknown/not verified; each linked dataset/model may carry a different license.
- Not verified: current status, downloadability, provenance, license and quality of every linked external resource; no exhaustive link checker was run.
