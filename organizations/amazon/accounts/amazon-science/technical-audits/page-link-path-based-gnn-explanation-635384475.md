# amazon-science/page-link-path-based-gnn-explanation

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/page-link-path-based-gnn-explanation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:36:35+00:00

## Project purpose

Code for the WWW2023 paper [PaGE-Link: Path-based Graph Neural Network Explanation for Heterogeneous Link Prediction](https://arxiv.org/pdf/2302.12465.pdf) by Shichang Zhang, Jiani Zhang, Xiang Song, Soji Adeshina, Da Zheng, Christos Faloutsos , and Yizhou Sun.

## Why this project is used

Code for the WWW2023 paper [PaGE-Link: Path-based Graph Neural Network Explanation for Heterogeneous Link Prediction](https://arxiv.org/pdf/2302.12465.pdf) by Shichang Zhang, Jiani Zhang, Xiang Song, Soji Adeshina, Da Zheng, Christos Faloutsos , and Yizhou Sun.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook
- Frameworks/libraries: Unknown / not established
- Dependency names: matplotlib, networkx, numpy, pytz, pyyaml, scikit-learn, scipy, tqdm
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: baselines/baseline_explainer.py, baselines/gnnexplainer_link.py, baselines/pgexplainer_link.py, data_processing.py

## Setup and usage

- Explainer Usage: - Run PaGE-Link to explain trained GNN models
- Explainer Usage: - A simple example is shown below
- Explainer Usage: python pagelink.py --dataset_name=aug_citation --save_explanation
- Explainer Usage: - Hyperparameters maybe specified in the .yaml file and pass to the script using the --config_path argument.
- Explainer Usage: python pagelink.py --dataset_name=synthetic --config_path=config.yaml --save_explanation
- Explainer Usage: - Train new GNNs for explanation
- Explainer Usage: - Run train_linkpred.py as the examples below
- Explainer Usage: python train_linkpred.py --dataset_name=aug_citation --save_model --emb_dim=128 --hidden_dim=128 --out_dim=128

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/page-link-path-based-gnn-explanation/blob/main/README.md
- README SHA: 587122a1775e849860ddf85aafe9c1365d9d38d5
- Manifests: requirements.txt
- Sampled source files: baselines/baseline_explainer.py, baselines/gnnexplainer_link.py, baselines/pgexplainer_link.py, data_processing.py
- Git tree state: captured
- Evidence fingerprint: d9a53c363641fb22e95b49b9363d1bda917372697012047cfe08487657124b1d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
