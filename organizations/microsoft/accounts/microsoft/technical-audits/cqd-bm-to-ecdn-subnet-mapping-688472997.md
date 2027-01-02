# microsoft/CQD-BM-to-eCDN-subnet-mapping

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/CQD-BM-to-eCDN-subnet-mapping
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:34:55+00:00

## Project purpose

Use this script to convert a Microsoft CQD building mapping exported file (TSV, CSV, etc.) to a Microsoft eCDN management console supported subnet mapping format.

## Why this project is used

Script that will convert Microsoft CQD building mapping to a Microsoft eCDN management console supported subnet mapping format.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell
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

- Usage: .\Convert-BuildingMappingToEcdnSubnetMapping.ps1 .\cqd_file-original.tsv -CountryCodesMapping (.\country_codes.ps1) -OutFilePath .\subnet-mapping.csv
- Usage: Where cqd_file-original.tsv is your exported building mapping file, and subnet-mapping.csv is the Microsoft eCDN compatible subnet mapping file.
- Usage: The source BM file is read only. Omitting -OutFilePath returns objects to the PowerShell pipeline instead of writing a CSV file. Use a different output path from the source file.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/CQD-BM-to-eCDN-subnet-mapping/blob/main/README.md
- README SHA: e4f2bcc1d736c0dca926bf89c98dc59d5c6e73b7
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 9f77a9099cde3b22a79efb450889431cace306982d5ffa7b8b00c749a6540d58

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
