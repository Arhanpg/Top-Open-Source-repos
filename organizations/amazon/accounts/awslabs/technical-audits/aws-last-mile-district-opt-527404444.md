# awslabs/aws-last-mile-district-opt

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-last-mile-district-opt
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:20:47+00:00

## Project purpose

This repository demonstrates our solution to the district optimization problem for package allocation and last mile planning). In our approach, we assemble basic geographic units, such as streets, post code areas, suburbs, into larger geographic districts known as **polygons**, in order to achieve some optimisation objectives or planning criteria. Packages are automatically allocated to different polygons based on the spatial matching between their addresses and the geo-fence of the established polygons. Our solution runs on SageMaker notebook instances.

## Why this project is used

This repository demonstrates our solution to the district optimization problem for package allocation and last mile planning). In our approach, we assemble basic geographic units, such as streets, post code areas, suburbs, into larger geographic districts known as **polygons**, in order to achieve some optimisation objectives or planning criteria. Packages are automatically allocated to different polygons based on the spatial matching between their addresses and the geo-fence of the established polygons. Our solution runs on SageMaker notebook instances.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, geopandas, metis, shapely
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: 01_data_download_bgu.py, 03_gen_dist_matrix.py, 04_gen_graph.py, 05_graph_partition.py

## Setup and usage

- Quick Start: Going through Step 1 to Step 7 by running the following terminal commands on a SageMaker notebook instance. Step 2 and Step 3 can also be integrated as a SageMaker processing job.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-last-mile-district-opt/blob/main/README.md
- README SHA: f2605588433ef961ceb96aac3f571f1081469fdb
- Manifests: requirements.txt
- Sampled source files: 01_data_download_bgu.py, 03_gen_dist_matrix.py, 04_gen_graph.py, 05_graph_partition.py
- Git tree state: captured
- Evidence fingerprint: 4e20e698328e4a2b4058576f9ec17897e263aa40701bdb870a84d95fd4bc8644

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
