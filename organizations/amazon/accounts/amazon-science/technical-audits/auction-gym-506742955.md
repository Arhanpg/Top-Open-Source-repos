# amazon-science/auction-gym

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/auction-gym
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:29:11+00:00

## Project purpose

This repository contains the source code for AuctionGym: a simulation environment that enables reproducible offline evaluation of bandit and reinforcement learning approaches to ad allocation and bidding in online advertising auctions.

## Why this project is used

AuctionGym is a simulation environment that enables reproducible evaluation of bandit and reinforcement learning methods for online advertising auctions.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Pillow, cycler, fonttools, joblib, kiwisolver, llvmlite, matplotlib, numba, numpy, packaging, pandas, pyparsing, python-dateutil, pytz, scikit-learn, scipy, seaborn, six, threadpoolctl, torch, tqdm, typing_extensions
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/Agent.py, src/Auction.py, src/AuctionAllocation.py

## Setup and usage

- Getting Started: We provide two introductory and exploratory notebooks. To open them, run jupyter notebook in the main directory and navigate to src.
- Getting Started: " *Getting Started with AuctionGym (1. Effects of Competition)* " simulates second-price auctions with varying levels of competition, visualising the effects on advertiser welfare and surplus, and revenue for the auctioneer.
- Getting Started: Analogosuly, " *Getting Started with AuctionGym (2. Effects of Bid Shading)* " simulates first-price auctions where bidders bid truthfully vs. when they shade their bids in a value-based manner.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/auction-gym/blob/main/README.md
- README SHA: 4949ce6ce300161c197f198ad6bf29871e24fb17
- Manifests: requirements.txt
- Sampled source files: src/main.py, src/Agent.py, src/Auction.py, src/AuctionAllocation.py
- Git tree state: captured
- Evidence fingerprint: f4daeb01cad3fc58aeecb8563d8452c5b5d1f0a903f09847b59c61e9e443f8dd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
