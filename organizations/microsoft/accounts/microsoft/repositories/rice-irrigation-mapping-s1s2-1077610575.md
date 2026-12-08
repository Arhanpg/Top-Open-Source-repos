# microsoft/rice-irrigation-mapping-s1s2

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/rice-irrigation-mapping-s1s2](https://github.com/microsoft/rice-irrigation-mapping-s1s2)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/rice-irrigation-mapping-s1s2/blob/main/README.md)
- README blob SHA: ed2c7462af508da46daed77dc29cc85b582be0ea
- README bytes captured: 23560
- README truncated at capture limit: False
- Repository ID: 1077610575
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A framework for classifying rice field irrigation methods (AWD vs CF) and sowing practices (DSR vs PTR) using Sentinel-1/2 satellite time series and machine learning. Paper: https://arxiv.org/pdf/2507.08605

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T03:46:52+00:00

### Short excerpt (up to 300 words)

> This is the first Additionally, use the following python scripts/inference/inference_districts.py \ --model-dir

### README headings

- Ricemapper: Mapping Rice Irrigation & Sowing from Sentinel Time-Series ([Paper](https://arxiv.org/pdf/2507.08605))
- Environment Setup
- Recreate Results
- Table 1: Classification Performance
- Extract the dataset
- Training a model
- Figures for comparison
- Example Usage:
- Basic comparison with single model
- Compare multiple models
- Create hybrid column with unmasked districts
- Error Analysis
- Example Usage:
- Basic error analysis for DSR task
- Error analysis for AWD task
- Arguments:
- Training Workflow
- Folder structure
- Generate summary stats
- Featurize each plot
- Generating Google Satellite Embedding features
- Export S1/ERA5/S2 Time Series with Google Earth Engine
- Train a model
- Train an ensemble of models
- Inference Workflow
- Generate summary statistics for each rice growing field
- Featurization
- Inference
- Basic Usage
- Full Example with All Options

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Generate summary stats

> This is the first

### Features and capabilities: Generating Google Satellite Embedding features

> Additionally, use the following

### Getting started and usage: Basic Usage

> python scripts/inference/inference_districts.py \ --model-dir

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 463,011 |
| Shell | 6,860 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: earthengine-api, einops, exactextract, fire, geopandas, ipykernel, jupyter, lightgbm, matplotlib, numpy, openpyxl, optuna, pandas, pyarrow, python-dotenv, rasterio, rioxarray, scikit-learn, scipy, seaborn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 14
- Forks at capture: 6
- Last updated: 2026-11-30T16:42:17Z
- Last pushed: 2026-11-02T18:49:40Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/rice-irrigation-mapping-s1s2)
- [README](https://github.com/microsoft/rice-irrigation-mapping-s1s2/blob/main/README.md)
- [Issues](https://github.com/microsoft/rice-irrigation-mapping-s1s2/issues)
- [Releases](https://github.com/microsoft/rice-irrigation-mapping-s1s2/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
