# microsoft/vision-datasets

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/vision-datasets](https://github.com/microsoft/vision-datasets)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/vision-datasets/blob/main/README.md)
- README blob SHA: 2fbffeb76d34f7c81dc05decb54de4dc69b87b75
- README bytes captured: 16471
- README truncated at capture limit: False
- Repository ID: 399311794
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:03:27+00:00

### Short excerpt (up to 300 words)

> This repo defines unified for img, targets, sample_idx_str

### README headings

- Vision Datasets
- Introduction
- Dataset Contracts
- Creating DatasetManifest
- Creating KeyValuePairDatasetManifest
- check schema dictionary example From `DATA_PREPARATION.md`
- test the first sample
- check dataset information dictionary example From `DATA_PREPARATION.md`
- test the first sample
- Loading IC/OD/VQA Datasets in KeyValuePair (KVP) Format:
- For MultiClass and MultiLabel IC dataset
- For OD dataset
- For VQA dataset
- Coco format
- Iris format
- Dataset management and access
- note that you can pass multiple datasets.json to DatasetHub, it can combine them all
- example: DatasetHub([ds_json1, ds_json2, ...])
- note that you can specify multiple usages in create_vision_dataset call
- example dataset_hub.create_vision_dataset('stanford-cars', version=1, usage=[Usages.TRAIN, Usages.VAL])
- Operations on manifests {#oom}
- Training with PyTorch
- Helpful commands

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> This repo defines unified

### Getting started and usage: example dataset_hub.create_vision_dataset('stanford-cars', version=1, usage=[Usages.TRAIN, Usages.VAL])

> for img, targets, sample_idx_str

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 428,380 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 19
- Forks at capture: 16
- Last updated: 2026-10-28T06:00:45Z
- Last pushed: 2026-10-28T06:01:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/vision-datasets)
- [README](https://github.com/microsoft/vision-datasets/blob/main/README.md)
- [Issues](https://github.com/microsoft/vision-datasets/issues)
- [Releases](https://github.com/microsoft/vision-datasets/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
