---
repository: paperswithcode/paperswithcode-data
url: https://github.com/paperswithcode/paperswithcode-data
category: research-scientific-computing
subcategory: research-code-datasets
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_readme_only
audit_date: 2026-12-04
verification_scope: README and root file inventory inspected; repository contains download pointers only, no source/build manifest or separate LICENSE file
---

# paperswithcode/paperswithcode-data

**GitHub:** [https://github.com/paperswithcode/paperswithcode-data](https://github.com/paperswithcode/paperswithcode-data)  
**Category:** Research and scientific computing / research-paper and code-link dataset  
**Default branch:** `master`  
**Audit status:** README/data-catalogue review only. The repository contains a README pointing to hosted dataset dumps; no local dataset files, application code, build manifest or separate LICENSE file were found in the inspected root listing.

## Technology stack

- **Project type:** Dataset discovery and download index for Papers with Code data.
- **Hosted data:** README links to Hugging Face datasets for papers and abstracts, paper-to-code links, evaluation tables, methods and datasets.
- **Data format/loading:** README says the methods/datasets data dump uses the SOTA Extractor JSON format and can be loaded using the associated Python classes.
- **Runtime/build:** No application runtime, dependency manifest or build system was present in the inspected root listing.
- **License:** README states that all data is licensed under Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0); no separate root LICENSE file was found.

## Core features

- Provides discovery links to downloadable Papers with Code dataset snapshots.
- Covers research papers/abstracts, links between papers and code, evaluation tables, methods and datasets.
- Points users to the SOTA Extractor format/code for loading part of the exported data.
- README says the data was regenerated daily at the time of that repository documentation snapshot.

## Why and how it is useful

This repository is useful as a starting point for building research metadata datasets, analyzing paper-to-code links, studying evaluation tables or connecting methods and datasets to their associated literature. It is a pointer/index rather than a data-processing toolkit; the actual files are hosted separately.

## Evidence and verification status

- [Upstream README](https://github.com/paperswithcode/paperswithcode-data/blob/master/README.md)
- [Papers with Code dataset archive](https://huggingface.co/datasets/pwc-archive)
- [SOTA Extractor](https://github.com/paperswithcode/sota-extractor)
- Verified: listed dataset dump categories, SOTA Extractor format reference, README refresh statement and CC BY-SA 4.0 data-license statement.
- **Freshness caveat:** README says the data is regenerated daily, but this audit did not verify the current update cadence or the last-modified date of each Hugging Face dataset.
- **License caveat:** The CC BY-SA 4.0 statement applies to the data described in the README. Check dataset cards and upstream source terms for each actual hosted dump and linked third-party material.
- Not verified: dataset completeness, current availability, row counts, update timestamps, data accuracy or license metadata on every hosted artifact.
