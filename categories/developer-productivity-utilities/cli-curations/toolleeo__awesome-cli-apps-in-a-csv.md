---
repository: toolleeo/awesome-cli-apps-in-a-csv
url: https://github.com/toolleeo/awesome-cli-apps-in-a-csv
category: developer-productivity-utilities
subcategory: cli-curations
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_readme_only
audit_date: 2026-12-03
verification_scope: README and CSV/data directory inspected; no root LICENSE or application build manifest found
---

# toolleeo/awesome-cli-apps-in-a-csv

**GitHub:** [https://github.com/toolleeo/awesome-cli-apps-in-a-csv](https://github.com/toolleeo/awesome-cli-apps-in-a-csv)  
**Category:** Developer productivity and utilities / command-line and terminal application catalogue  
**Default branch:** `master`  
**Audit status:** README/data-catalogue review only. The repository is a curated list stored in CSV files; no standalone software runtime or root LICENSE file was found in the inspected listing.

## Technology stack

- **Project type:** Curated directory of command-line and terminal UI applications.
- **Primary data:** CSV files under `data/`, with a generated Markdown/README presentation.
- **Rendering helper:** A small Python script `cli2md.py` converts the CSV source into Markdown.
- **Runtime/build:** No installable application package or software build manifest was found in the inspected root.
- **License:** No root LICENSE file was present in the inspected listing; reuse permissions for the catalogue data are not established by the reviewed files.

## Core features

- Organizes CLI/TUI applications by category and provides source links.
- README snapshot reports 2,226 tools across 87 categories.
- Maintainer asks contributors to edit the CSV source rather than editing the generated README directly.
- README contains an explicit quality-control warning about low-quality/poorly maintained AI-generated submissions and says inclusion is subject to maintainer evaluation.

## Why and how it is useful

This repository is useful for discovering terminal tools in areas such as file management, text/data processing, system monitoring, networking and developer workflows. It is a catalogue rather than a curated ranking or an application that installs or manages the listed tools.

## Evidence and verification status

- [Upstream README](https://github.com/toolleeo/awesome-cli-apps-in-a-csv/blob/master/README.md)
- [CSV source directory](https://github.com/toolleeo/awesome-cli-apps-in-a-csv/tree/master/data)
- [README generation script](https://github.com/toolleeo/awesome-cli-apps-in-a-csv/blob/master/cli2md.py)
- Verified: CSV-first contribution workflow, README's 2,226-entry/87-category snapshot, maintainer's quality note and root file inventory.
- **Freshness caveat:** The repository's README count is a snapshot and will change as entries are added or removed. Check each linked tool's own releases and maintenance history.
- **License caveat:** No root LICENSE was found. Do not assume that listed software or the catalogue data itself is licensed for redistribution simply because the repository is public.
- Not verified: all listed programs, metadata accuracy, link health, maintenance status or quality of individual entries.
