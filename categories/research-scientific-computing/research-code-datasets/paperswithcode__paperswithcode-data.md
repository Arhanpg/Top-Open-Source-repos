---
repository: paperswithcode/paperswithcode-data
url: https://github.com/paperswithcode/paperswithcode-data
category: research-scientific-computing
subcategory: research-code-datasets
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_readme_only
audit_date: 2026-12-04
verification_scope: README-only repository; no code, dataset payload, build manifest or root LICENSE found in the inspected listing
---

# paperswithcode/paperswithcode-data

**GitHub:** [https://github.com/paperswithcode/paperswithcode-data](https://github.com/paperswithcode/paperswithcode-data)  
**Category:** Research and scientific computing / research-paper and code-link datasets  
**Default branch:** `master`  
**Audit status:** README-only review. The inspected repository contains only a README that links to data dumps hosted on Hugging Face; the dataset payloads are not stored in this repository.

## Technology stack

- **Project type:** Dataset distribution index for Papers with Code.
- **Linked datasets:** Papers with abstracts, paper-to-code links, evaluation tables, methods and datasets.
- **Data format:** README says one JSON dump uses the `sota-extractor` format and can be loaded using that project's Python classes.
- **Update claim:** README says the source data is regenerated daily.
- **License stated in README:** CC BY-SA 4.0 for all data.
- **Runtime/build:** No application source, package manifest or build system was present in the inspected repository.

## Core features

- Points users to the full datasets behind Papers with Code.
- Separates paper metadata, links between papers and implementations, evaluation results, methods and benchmark datasets.
- Describes the expected JSON format for the SOTA extraction dataset.
- Links to the `sota-extractor` repository for loading the JSON data.

## Why and how it is useful

This repository is useful as a pointer to research metadata and benchmark/code-link datasets. It can help build a literature-to-implementation catalogue or connect a paper's claimed result to a code repository and evaluation table. The actual data must be obtained from the linked Hugging Face datasets.

## Evidence and verification status

- [Upstream README](https://github.com/paperswithcode/paperswithcode-data/blob/master/README.md)
- [Papers with Code dataset archive](https://huggingface.co/datasets/pwc-archive)
- [SOTA Extractor](https://github.com/paperswithcode/sota-extractor)
- [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- Verified: linked dataset categories, described JSON format, daily-regeneration statement and CC BY-SA 4.0 declaration in the README.
- **Source boundary:** No data files were present in the repository root listing. This audit does not inspect the external Hugging Face payloads or their record-level completeness.
- **License caveat:** The README states CC BY-SA 4.0 for the data; attribution and share-alike terms should be reviewed for downstream redistribution. No separate root LICENSE file was found.
- Not verified: dataset size, freshness, link availability, schema consistency, paper/code matching accuracy or completeness of evaluation results.
