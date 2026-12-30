# GoogleCloudPlatform/dataplexutils

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dataplexutils
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:48:52+00:00

## Project purpose

Copyright 2024 Google LLC

## Why this project is used

Copyright 2024 Google LLC

## Core features

- Automated Draft Generation: Reduces manual effort by generating initial descriptions for BigQuery tables and columns.: Automated Draft Generation: Reduces manual effort by generating initial descriptions for BigQuery tables and columns.
  - Evidence: README.md#Key Features:
- Human-in-the-Loop Review: Provides a dedicated UI for reviewing, editing, commenting on, and accepting generated descriptions.: Human-in-the-Loop Review: Provides a dedicated UI for reviewing, editing, commenting on, and accepting generated descriptions.
  - Evidence: README.md#Key Features:
- Staging and Acceptance Workflow: Generated descriptions are held as 'drafts' until explicitly accepted by a user.: Staging and Acceptance Workflow: Generated descriptions are held as 'drafts' until explicitly accepted by a user.
  - Evidence: README.md#Key Features:
- Configurable Options: Allows users to specify what information should be used in the description generation process (e.g., lineage, data quality).: Configurable Options: Allows users to specify what information should be used in the description generation process (e.g., lineage, data quality).
  - Evidence: README.md#Key Features:
- External Documentation Integration: Can leverage external documentation (like a PDF) to enhance the generated descriptions.: External Documentation Integration: Can leverage external documentation (like a PDF) to enhance the generated descriptions.
  - Evidence: README.md#Key Features:
- Comparison View: Allows side-by-side comparison (diff view) of current and draft descriptions.: Comparison View: Allows side-by-side comparison (diff view) of current and draft descriptions.
  - Evidence: README.md#Key Features:
- Rich Text Editing: Supports editing descriptions using a rich text editor.: Rich Text Editing: Supports editing descriptions using a rich text editor.
  - Evidence: README.md#Key Features:
- Regeneration Option: Users can mark items for regeneration if the draft is unsatisfactory.: Regeneration Option: Users can mark items for regeneration if the draft is unsatisfactory.
  - Evidence: README.md#Key Features:

## Technology stack

- Languages: Python, TypeScript, Jupyter Notebook, JavaScript, Shell, CSS, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @mui/icons-material, @tinymce/tinymce-react, dataplexutils_metadata_wizard-0.0.2.tar.gz, db-dtypes, fastapi, fastapi-cors, google-auth, google-cloud-aiplatform, google-cloud-bigquery, google-cloud-datacatalog, google-cloud-datacatalog-lineage, google-cloud-dataplex, google-cloud-storage, pandas, requests, toml, uvicorn
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/backend_apis/main.py, src/cli/metadata_wizard_cli/cli.py, src/frontend/metadata-wizard-app/src/App.js, src/frontend/metadata-wizard-app/src/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dataplexutils/blob/main/README.md
- README SHA: eebfac4fba2d730305baf7bb5fb1678153bce161
- Manifests: package.json, requirements.txt, src/backend_apis/Dockerfile, src/backend_apis/requirements.txt, src/cli/setup.py, src/package/pyproject.toml
- Sampled source files: src/backend_apis/main.py, src/cli/metadata_wizard_cli/cli.py, src/frontend/metadata-wizard-app/src/App.js, src/frontend/metadata-wizard-app/src/index.js
- Git tree state: captured
- Evidence fingerprint: ffc9847da37fd6efa3e6ebf72b6ea66def185f5710dacaefa6ecef3911d05aa0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
