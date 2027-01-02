# awslabs/emr-notebooks-magics

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/emr-notebooks-magics
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:40:00+00:00

## Project purpose

This repository contains iPython magics that can be used in Amazon EMR Notebooks.

## Why this project is used

Jupyter magics for EMR Notebooks.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: emr_notebooks_magics/__init__.py, emr_notebooks_magics/execute_emr_notebook.py, emr_notebooks_magics/generate_s3_presigned_url.py, emr_notebooks_magics/mount_workspace_dir.py

## Setup and usage

- Usage: * %generate_s3_download_url magic generates presigned url for S3 objects so that it can be downloaded from the Jupyter Notebook.
- Usage: Refer %generate_s3_download_url? for help.
- Usage: * Generate download url for a S3 object specifying full S3 path.
- Usage: %generate_s3_download_url s3://my_bucket/path/to/s3/object
- Usage: * Generate download url for a file in the Workspace specifying path relative to Workspace root.
- Usage: %generate_s3_download_url relative/path/to/workspace/file
- Usage: * %mount_workspace_dir magic mounts Workspace files on the EMR cluster instance using FUSE based filesystem.
- Usage: Refer %mount_workspace_dir? for help.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/emr-notebooks-magics/blob/main/README.md
- README SHA: cb6aeb428c6f1312c0ddc9f06ca5b75c4ddf87ea
- Manifests: setup.py
- Sampled source files: emr_notebooks_magics/__init__.py, emr_notebooks_magics/execute_emr_notebook.py, emr_notebooks_magics/generate_s3_presigned_url.py, emr_notebooks_magics/mount_workspace_dir.py
- Git tree state: captured
- Evidence fingerprint: ee2547aadedd6b589682bd6f09d95b955b9794bceff1c9c8cafe8f3a272872a9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
