# amazon-science/object-centric-vol

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/object-centric-vol
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:31:33+00:00

## Project purpose

> **Unsupervised Open-Vocabulary Object Localization in Videos** > Ke Fan\*, Zechen Bai\*, Tianjun Xiao, Dominik Zietlow, Max Horn, Zixu Zhao, Carl-Johann Simon-Gabriel, Mike Zheng Shou, Francesco Locatello, Bernt Schiele, Thomas Brox, Zheng Zhang†, Yanwei Fu†, Tong He

## Why this project is used

> **Unsupervised Open-Vocabulary Object Localization in Videos** > Ke Fan\*, Zechen Bai\*, Tianjun Xiao, Dominik Zietlow, Max Horn, Zixu Zhao, Carl-Johann Simon-Gabriel, Mike Zheng Shou, Francesco Locatello, Bernt Schiele, Thomas Brox, Zheng Zhang†, Yanwei Fu†, Tong He

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Pillow, decord, einops, ftfy, matplotlib, numpy, opencv-python, regex, scikit-image, scikit-learn, scipy, tensorboard, tensorboardX, timm, torchmetrics, tqdm
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: data/__init__.py, data/resize_imagenet_VID.sh, data/resize_short_bar_resize_patch.py, data/vid_dataset_eval.py

## Setup and usage

- Installation: This codebase is tested under PyTorch 1.11.0. You can config your PyTorch according to your machine and CUDA.
- Installation: git clone git@github.com:amazon-science/object-centric-vol.git
- Installation: cd object-centric-vol
- Installation: conda create --name OV-VOL -y python=3.9
- Installation: source activate OV-VOL
- Installation: conda install ipython pip
- Installation: conda install pytorch=1.11.0 torchvision cudatoolkit=10.0 -c pytorch
- Installation: pip install -r requirements.txt

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/object-centric-vol/blob/main/README.md
- README SHA: 53b1fe2d740929bb3e17f8431fd23be4c68583be
- Manifests: requirements.txt
- Sampled source files: data/__init__.py, data/resize_imagenet_VID.sh, data/resize_short_bar_resize_patch.py, data/vid_dataset_eval.py
- Git tree state: captured
- Evidence fingerprint: 48a66cfa075fbfe7f2b1bbb04692dc8fa10b0fd91b61e612bb72d54871f282d8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
