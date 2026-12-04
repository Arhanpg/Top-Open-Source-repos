# amazon-science/Network-Usable-Info-Framework

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/Network-Usable-Info-Framework
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:43:37+00:00

## Project purpose

Lee, M.C., Yu, H., Zhang, J., Ioannidis, V.N., Song, X., Adeshina, S., Zheng, D., and Faloutsos, C., “NetInfoF Framework: Measuring and Exploiting Network Usable Information”. International Conference on Learning Representations (ICLR), 2024. (Spotlight)

## Why this project is used

Lee, M.C., Yu, H., Zhang, J., Ioannidis, V.N., Song, X., Adeshina, S., Zheng, D., and Faloutsos, C., “NetInfoF Framework: Measuring and Exploiting Network Usable Information”. International Conference on Learning Representations (ICLR), 2024. (Spotlight)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: dgl, gdown, numpy, ogb, pandas, pybind11, scikit_learn, scipy, torch, torch_geometric, torch_scatter, tqdm
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/data/__init__.py, src/data/synthetic.py, src/data/utils.py

## Setup and usage

- Usage: 1. Install required packages:
- Usage: pip install -r requirements.txt
- Usage: 2. Compile C++ random walk code:
- Usage: g++ -O3 -Wall -shared -std=c++11 -fPIC $(python3 -m pybind11 --includes) src/rwcpp.cpp -o src/rwcpp$(python3-config --extension-suffix)
- Usage: python src/main.py --dataset cora --hitK 100 --T 200 --print_probe True

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/Network-Usable-Info-Framework/blob/main/README.md
- README SHA: 3803101a05308b33739066052f11016dbe83eef2
- Manifests: requirements.txt
- Sampled source files: src/main.py, src/data/__init__.py, src/data/synthetic.py, src/data/utils.py
- Git tree state: captured
- Evidence fingerprint: ac2fc9db1f24c77c1007d8f2dd49c5fd0ebe31e63a08819b787e9bbf59e3cc32

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
