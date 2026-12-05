# rapidsai/plotly-dash-rapids-census-demo

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/plotly-dash-rapids-census-demo
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:21:58+00:00

## Project purpose

1. Map chart shows the total population points for chosen view and selected area 2. Top counties bar show the top 15 counties for chosen view and selected area 3. Bottom counties bar show the bottom 15 counties for chosen view and selected area 4. Race Distribution shows distribution of individual races across blocks for chosen view and selected area

## Why this project is used

1. Map chart shows the total population points for chosen view and selected area 2. Top counties bar show the top 15 counties for chosen view and selected area 3. Bottom counties bar show the bottom 15 counties for chosen view and selected area 4. Race Distribution shows distribution of individual races across blocks for chosen view and selected area

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, CSS, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: plotly_demo/app.py, data_prep_total_population/SeparateTotalDatasetsByState.py, entrypoint.sh, plotly_demo/dask_app.py

## Setup and usage

No setup information established.

## Limitations and caveats

- FAQ and Known Issues: **What hardware do I need to run this locally?** To run you need an NVIDIA GPU with at least 32GB of memory(or 2 GPUs with equivalent GPU memory when running dask version), at least 32GB of system memory.
- FAQ and Known Issues: **How did you compute migration?** Migration was computed by comparing the block level population for census 2010 and 2020
- FAQ and Known Issues: **How did you compare population having block level boundary changes?** Relationship Files provides the 2010 Census Tabulation Block to 2020 Census Tabulation Block Relationship Files. Block relationships may be one-to-one, many-to-one, one-to-many, or many-to-many. Population count was computed in proportion to take into account the division and c
- FAQ and Known Issues: **How did you determine race?** Race for stationary and inward migration individuals was randomly assigned within a block but they add up accurately at the block level. However, due to how data is anonymized, race for outward migration population could not be calculated.
- FAQ and Known Issues: **How did you get individual point locations?** The population density points are randomly placed within a census block and associated to match distribution counts at a census block level.
- FAQ and Known Issues: **How are the population and distributions filtered?** Use the box select tool icon for the map or click and drag for the bar charts.
- FAQ and Known Issues: **Why is the population data from 2010 and 2020?** Only census data is recorded on a block level, which provides the highest resolution population distributions available. For more details on census boundaries refer to the TIGERweb app.
- FAQ and Known Issues: **The dashboard stop responding or the chart data disappeared!** This is likely caused by an Out of Memory Error and the application must be restarted.

## Evidence and provenance

- README: https://github.com/rapidsai/plotly-dash-rapids-census-demo/blob/main/README.md
- README SHA: b12e6fc2882f37d6caa259089442a068ddf9981d
- Manifests: Dockerfile
- Sampled source files: plotly_demo/app.py, data_prep_total_population/SeparateTotalDatasetsByState.py, entrypoint.sh, plotly_demo/dask_app.py
- Git tree state: captured
- Evidence fingerprint: 8006778b803d3e400ea8a387d0f38d8580c807f23563bde8c4dc657d50a40a75

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
