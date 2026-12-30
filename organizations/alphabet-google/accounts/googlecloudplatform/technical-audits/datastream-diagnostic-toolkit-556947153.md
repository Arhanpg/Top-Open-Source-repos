# GoogleCloudPlatform/datastream-diagnostic-toolkit

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/datastream-diagnostic-toolkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T10:04:37+00:00

## Project purpose

by Shane Borden (datastream-diagnostic-toolkit)

## Why this project is used

Scripts used to collect diagnostic information for the Google Datastream product

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PLSQL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

- Compatibility and Fixup Scripts: Located within the zipfile are two files that can be used to report fixups for the user and database should they be missing permisisons parameters etc.
- Compatibility and Fixup Scripts: * datastream_diag_user_fixup\_[hostname]\_[instance_name]\_[report_date].sql
- Compatibility and Fixup Scripts: * datastream_diag_db_fixup\_[hostname]\_[instance_name]\_[report_date].sql
- Compatibility and Fixup Scripts: Also contained within the zip file is a comprehensive report detailing object counts as well as objects that may not be supported by Datastream. Details of that report can be found in the file:
- Compatibility and Fixup Scripts: * datastream_diag_comprehensive_db_check\_[hostname]\_[instance_name]\_[report_date].txt
- Limitations: 1. The scripts are designed to run via SQLPlus and have not been tested with other tools such as SQLDeveloper.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/datastream-diagnostic-toolkit/blob/main/README.md
- README SHA: fb37e2b9db13e117ed2e11ebd8beb3b32739fff0
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: a4fe5145a588904fc52746e52c1bfd223ee0637806b4768d4d3eb37aff310722

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
