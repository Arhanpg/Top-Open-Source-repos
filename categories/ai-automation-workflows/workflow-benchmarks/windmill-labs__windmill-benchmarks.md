---
repository: windmill-labs/windmill-benchmarks
url: https://github.com/windmill-labs/windmill-benchmarks
category: ai-automation-workflows
subcategory: workflow-benchmarks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README and 2026-09 benchmark run README reviewed; raw run files were not independently recalculated
---

# windmill-labs/windmill-benchmarks

**GitHub:** [https://github.com/windmill-labs/windmill-benchmarks](https://github.com/windmill-labs/windmill-benchmarks)  
**Category:** AI automation and workflow systems / workflow-engine benchmarks  
**Default branch:** `main`  
**Audit status:** Manual static review of the published benchmark protocol and raw-result layout. This repository contains comparative benchmark harnesses/results, not a workflow orchestration engine.

## Technology stack

- **Project type:** Benchmark protocol, reproducibility scripts and measured result data.
- **Benchmark artifacts:** Docker Compose files, engine-specific workflow definitions, runner/extractor scripts and raw JSON task timings.
- **Compared engines:** Windmill, Hatchet, Temporal, Prefect, Apache Airflow and Kestra.
- **Workload language:** Python, using a recursive Fibonacci function to create short and longer tasks.
- **Execution hardware for the 2026-09 run:** One AWS EC2 m7i.xlarge per engine (4 vCPU, 16 GiB), one engine per box, in us-east-2.
- **License:** No root LICENSE file was present in the inspected repository root listing; license is not verified.

## Core features

- Publishes an earlier 2025 comparison and a later September 2026 benchmark run.
- The 2026-09 run compares six workflow engines on two sequential workloads:
  - 40 sequential tasks, each computing `fibo(10)`, intended to expose per-task orchestration overhead.
  - 10 sequential tasks, each computing `fibo(33)`, intended to measure orchestration overhead on top of several seconds of actual computation.
- Stores the Compose configurations, workflow definitions, runner/extractor scripts and raw per-task JSON results alongside the report.
- Provides `validate.py` for invariant checks across 23 run files and `aggregate.py` for generating result tables.
- Documents the run date (15 September 2026), machine type, OS/container environment and engine versions.

## Why and how it is useful

This repository is useful for comparing orchestration overhead under a specific, controlled sequential-workload setup, and for studying how to structure a reproducible cross-engine benchmark. Its raw artifacts make it possible to inspect how the measurements were obtained and to rerun the aggregation. It is not evidence of general-purpose throughput or best overall workflow-engine performance.

## Evidence and verification status

- [Upstream README](https://github.com/windmill-labs/windmill-benchmarks/blob/main/README.md)
- [2026-09 benchmark protocol and results](https://github.com/windmill-labs/windmill-benchmarks/blob/main/competitors/2026-09/README.md)
- [Raw benchmark directory](https://github.com/windmill-labs/windmill-benchmarks/tree/main/competitors/2026-09)
- Verified: compared engines, run date, workload definitions, hardware layout, stated validation/aggregation scripts and benchmark limitations.
- **Interpretation caveat:** The run is deliberately sequential and the README explicitly says it does not measure throughput, parallel fan-out or scheduling under contention. Do not extrapolate these measurements to a high-concurrency production workload.
- **Provenance caveat:** Published numbers are from the repository's benchmark report. This audit did not rerun the engines, verify every raw JSON file or independently reproduce the table.
- **License:** Not verified from the root listing; inspect any individual scripts/artifacts and their provenance before redistribution.
