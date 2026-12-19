# google/auction-insights-visualization

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/auction-insights-visualization
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:14:36+00:00

## Project purpose

__Visualize auction insights data over time, broken down by domain, with filtering, directly in Data Studio.__

## Why this project is used

Visualize auction insights over time, broken down by domain, with filtering, directly in Data Studio.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aiVizSource.js, deploy.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: - __Incompatible with data control__
- Limitations: Community visualizations are not compatible with the Data Studio data control.
- Limitations: It is, however, possible to add a filter control with the dimension __Account / description__ to select a specific account amongst the maximum 50 linked accounts.
- Limitations: - __No keyword-level segmentation__
- Limitations: Keyword-level insights are not exposed by the Google Ads connector and can thus not be visualized.
- Limitations: It is, however, possible to add filter controls to select a specific account, campaign, or ad group.
- Limitations: __This is not an officially supported Google product.__

## Evidence and provenance

- README: https://github.com/google/auction-insights-visualization/blob/master/README.md
- README SHA: 2a44dfdcdb644a049fbf526c6bff90056db2cb9c
- Manifests: none
- Sampled source files: aiVizSource.js, deploy.sh
- Git tree state: captured
- Evidence fingerprint: 957f10bfe34545019eb0d1ac7b7765f134de83c52c35bd11dba1c5f8d1e780c8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
