# Azure/Synapse-Lake-Databases-Synthetic-Data-Generator

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Synapse-Lake-Databases-Synthetic-Data-Generator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:44:58+00:00

## Project purpose

This repository contains a notebook which creates synthetic data for a Lake Database. It does fill data on all the tables of a lake database often created with a database template. The templates are pure metadata and are created empty. It is designed to populate an empty database. If the lake database data exists, it will be deleted. The created tables size order of magnitude will be 1x, 10x and 100x from the base size. Base size of tables is 1000 rows. We can pass the size parameter to the creation method. Table size is generated with a 10% random variation to avoid having the exact same length.

## Why this project is used

Main purpose of this repo is to generate fake data to support demos, tests and sandboxes.  This repo contains open source code in python, designed to work inside a Synapse workspace. It is built inside a Synapse notebook which fills all the tables of any industry database model.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook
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

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Synapse-Lake-Databases-Synthetic-Data-Generator/blob/main/README.md
- README SHA: 86bcd0c3c8e6fce6e6c151a74df2007639bc208e
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 9efa6ab47c97d831ebcf184c58e2198f8cc097746f284d2a128f4f81ec4abf78

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
