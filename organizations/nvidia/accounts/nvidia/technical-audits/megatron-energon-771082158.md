# NVIDIA/Megatron-Energon

- Repository: https://github.com/NVIDIA/Megatron-Energon
- Default branch / repository ID: develop / 771082158
- Stars at review: 397
- Licence: BSD-3-Clause for project source; the root LICENSE lists separate licences for Python package dependencies and should be retained in redistributions.
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Project purpose

Megatron-Energon is a multimodal data-loading framework for Megatron-LM. It can also be used independently to prepare, shard, blend, load and checkpoint multimodal datasets at scale.

## Core features

- WebDataset and JSONL dataset preparation, indexing and split configuration.
- Multimodal image/audio/video sample decoding and task encoders.
- Dataset blending and deterministic sample selection across ranks/workers.
- Fork/thread worker data loading, prefetching, pin-memory pipelines and worker-state checkpoint/restore.
- Optional Parquet flavor with random access and sequential batch streaming.

## Technology and architecture

- Python >=3.11, PyTorch, WebDataset and optional PyArrow for Parquet support.
- DataLoader exposes worker type, prefetch factor, worker-request timeout, shutdown timeout, watchdog timeout, fail-on-timeout and checkpoint/restore state.
- DataLoader explicitly requires shutdown to avoid leaking workers; the loader takes ownership of its dataset and closes it during shutdown.
- Parquet reader maps a global sample index to file and row group, caches open Parquet files per worker (default cache size 5), and streams consecutive rows in batches (default 256).
- A random indexed read decodes the entire Parquet row group containing that row, while sequential iter_slice decodes in configured batches; this has material memory implications for large row groups.

## Reliability, data-integrity and deployment caveats

- Set explicit worker timeouts, watchdog behavior and shutdown handling for long-running training jobs; a data-loader process that is not explicitly shut down may leak worker processes.
- Tune Parquet row-group sizes, cache size and stream batch size against actual host RAM and file-descriptor budgets; random access may decode a full row group.
- Treat dataset metadata, tar/Parquet files, remote storage credentials and media decoders as trusted-input boundaries. Pin dataset revisions and validate manifests before starting distributed training.
- The root LICENSE contains additional upstream dependency licence text after the project BSD-style grant; preserve those notices and inspect transitive packages independently.
- No confirmed vulnerability was established by this selected static review.

## Evidence and review boundary

- [README and quick-start dataset commands](https://github.com/NVIDIA/Megatron-Energon/blob/develop/README.md)
- [BSD-3-Clause project LICENSE and dependency notices](https://github.com/NVIDIA/Megatron-Energon/blob/develop/LICENSE)
- [pyproject.toml](https://github.com/NVIDIA/Megatron-Energon/blob/develop/pyproject.toml)
- [Worker, prefetch and checkpoint lifecycle](https://github.com/NVIDIA/Megatron-Energon/blob/develop/src/megatron/energon/dataloader/dataloader.py)
- [Parquet random/stream reader](https://github.com/NVIDIA/Megatron-Energon/blob/develop/src/megatron/energon/flavors/parquet/reader.py)
- [Reader lifecycle contracts](https://github.com/NVIDIA/Megatron-Energon/blob/develop/src/megatron/energon/flavors/common/reader.py)
- [Public loader construction API](https://github.com/NVIDIA/Megatron-Energon/blob/develop/src/megatron/energon/loader.py)

No install, sample preparation, worker launch, distributed training, checkpoint round-trip, Parquet dataset load, benchmark or security test was performed.
