---
repository: llm-d/llm-d
url: https://github.com/llm-d/llm-d
category: devops-cloud-infrastructure
subcategory: inference-infrastructure
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T1 / E1 / Production-oriented.
---

# llm-d/llm-d

**GitHub:** [https://github.com/llm-d/llm-d](https://github.com/llm-d/llm-d)  
**Category:** devops-cloud-infrastructure / inference-infrastructure  
**Source-report category:** 14. DevOps, Cloud and Infrastructure  
**Stars in report (2026-12-02):** 5,400  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



> Classification note: The report lists this under category 14 (DevOps, Cloud and Infrastructure); this dossier is filed under DevOps / Cloud / Infrastructure because the report's own description identifies its primary role as infrastructure/deployment.

## What it does

Kubernetes-native distributed LLM inference control plane built above vLLM and SGLang using Kubernetes Gateway API Inference Extension —solving prefix-cache misses, prefill/decode interference, and multi-tenant GPU QoS across large accelerator clusters.

## Why it is useful

Vendor-neutral CNCF Sandbox project (Mar 2026) founded by Red Hat, Google Cloud, IBM Research, CoreWeave, and NVIDIA, deployed in production by Mistral AI and Red Hat AI.

## Core features

Prefix-cache-aware & predicted-latency routing; hierarchical KV-cache offloading to CPU/disk; disaggregated prefill/decode + Wide Expert-Parallelism (tested on DeepSeek-V4, GLM-5.2, Qwen3.5-397B, Kimi K3); agent-aware session routing & native Responses API state; multi-tenant QoS, router HA, zero-downtime lockstep rollouts, OpenAI Batch API.

## Technology stack

Kubernetes >=1.29 (>=1.33.0 recommended), Helm charts, Gateway API Inference Extension, LeaderWorkerSet/DisaggregatedSet, Kueue, vLLM >=0.10.0, NIXL >=0.5.0, UCX >=0.19.0, NVSHMEM >=3.3.9 (NVIDIA); also supports Slurm/Ray/bare-metal.

## Architecture

Intelligent routing proxy + KV-cache indexer coordinating disaggregated prefill and decode vLLM/SGLang worker pods across NVLink/InfiniBand/RoCE/Infinity Fabric/TPU ICI interconnects.

## Installation and quick start

Deploy via official Helm charts and "Optimized Baseline" well- lit path recipes across AKS, GKE, DOKS, OpenShift, or minikube for single-host development.

## Practical use cases and integration

Enterprise multi-GPU clusters serving reasoning/MoE models (DeepSeek-V4, Llama 3.1/3.3 70B) and multi-turn enterprise agent fleets.

## Community and trend evidence

Project-authored benchmarks report 3× output throughput / 2× TTFT on 4× AMD MI300X, 13.9× throughput via hierarchical KV offloading on 4× H100 (250 concurrent users), and 50k tok/s on 16×16 B200; recommended for Kubernetes inference in Sep 2026 (ranjankumar.in).

## License and security

Apache-2.0 under CNCF neutral governance with SECURITY.md and multi-tenant flow control.

## Limitations and risks

Steep datacenter infrastructure requirements (80+ cores, 500 GiB RAM, 100Gbps+ NICs, H100/B200/MI250X+/TPU v5e+ for full recipes); unnecessary complexity for single-node setups; published benchmarks are project-authored.

## Engineering value score

9.27 / 10 (Usefulness: 9.5 | Popularity: P3 (C:8.5) | Trend: T1 (A:9.8) — U:9.5 P:9.0 I:9.6 Q:9.2 D:9.2 C:8.5 A:9.8 N:9.4 G:9.4 R:9.2).

## Evidence and audit status

Directly browsed GitHub repo, llm-d.ai/docs/infrastructure, and CNCF listing (github.com/llm-d/llm-d). README, hardware prerequisites, and CNCF governance verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
