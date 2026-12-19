# google/async-request-dispatcher-rs

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/async-request-dispatcher-rs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T19:02:32+00:00

## Project purpose

---

## Why this project is used

---

## Core features

- **Async request handling:** Uses tokio tasks and channels to process jobs concurrently.: **Async request handling:** Uses tokio tasks and channels to process jobs concurrently.
  - Evidence: README.md#Features
- **Least-loaded worker selection:** Requests are routed to the worker with the lowest total load (active + queued jobs).: **Least-loaded worker selection:** Requests are routed to the worker with the lowest total load (active + queued jobs).
  - Evidence: README.md#Features
- **Session affinity:** Optionally routes requests from the same session to the same worker within a configurable TTL.: **Session affinity:** Optionally routes requests from the same session to the same worker within a configurable TTL.
  - Evidence: README.md#Features
- **Worker metrics:** Tracks in-flight jobs, queue length, capacity, and errors for observability.: **Worker metrics:** Tracks in-flight jobs, queue length, capacity, and errors for observability.
  - Evidence: README.md#Features
- **Configurable concurrency:** Each worker has a semaphore-limited concurrency to prevent overload.: **Configurable concurrency:** Each worker has a semaphore-limited concurrency to prevent overload.
  - Evidence: README.md#Features

## Technology stack

- Languages: Rust, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: anyhow, axum, dashmap, env_logger, firestore, google-cloud-aiplatform-v1, google-cloud-auth, google-cloud-gax, http, log, serde, serde_json, thiserror, tokio, uuid
- Build/package tools: Cargo manifest, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lib.rs, src/constants.rs, src/worker_pool.rs

## Setup and usage

- Usage Example: use axum::{routing::post, Router};
- Usage Example: let workers = spawn_workers(num_cpus::get(), move |req| {
- Usage Example: // Handle request asynchronously
- Usage Example: process_request(req).await
- Usage Example: let wp = WorkerPool::new(workers, std::time::Duration::from_secs(30));
- Usage Example: let app = Router::new().route("/submit", post({
- Usage Example: move |req| async move {
- Usage Example: lb.submit(Some("session-id"), req).await

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/async-request-dispatcher-rs/blob/main/README.md
- README SHA: 587c241ad5feccc0bbca1c34d4978864a7b3607e
- Manifests: Cargo.toml, Dockerfile
- Sampled source files: src/lib.rs, src/constants.rs, src/worker_pool.rs
- Git tree state: captured
- Evidence fingerprint: b6417efa439f48713c3a51deeec02e60f172bc72a099276fe39174720b193864

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
