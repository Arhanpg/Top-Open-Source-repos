# Repository technical-audit progress

Updated: 2026-12-18T17:02:00+05:30

## Latest run

- Processed: 200
- Errors: 0
- Semantic model configured: no

## Catalogue coverage

- Inventory records: 33806
- YAML audit records: 6011
- Markdown dossiers expected: 6011
- evidence_only: 5849
- insufficient_evidence: 59
- manual_reviewed: 103

## Status definitions

- llm_interpreted: model interpretation grounded in inspected evidence; not human sign-off, tests, security scan or exhaustive source review.
- evidence_only: deterministic evidence captured; semantic interpretation pending.
- llm_error: model call failed; evidence-only output retained.
- insufficient_evidence: no usable README or meaningful description located.
- manual_reviewed: curated human-checked record.

Counts describe generated files, not a claim that every repository is fully audited.


## Manual review batch — 2026-12-18 (AI infrastructure and Cosmos)

Four existing project dossiers were manually reviewed against current upstream source, licences, deployment manifests and selected implementation files: ai-dynamo/grove, ai-dynamo/snapshot, nvidia-cosmos/cosmos-rl and nvidia-cosmos/cosmos-reason2. Grove's chart binds a cluster-scoped controller role to an operator service account; automount is disabled by default, while its supplementary managed-resource authorizer is disabled by default and automatic webhook certificates are self-signed unless external provisioning is configured. Snapshot's node agent and PageBroker run privileged with host PID/IPC/network access and host-level mounts by design; the deployment therefore belongs inside the cluster's trusted computing base. Positive safeguards include store-specific Secret/ConfigMap RBAC, pod-bound service-account token verification and signed release artefacts from v0.2.0 onward. Cosmos-RL's dispatcher FastAPI app has no authentication middleware or route dependency visible in the inspected app and binds to 0.0.0.0; its control-plane routes should remain on a trusted private network. Cosmos-RL's README announces migration to Cosmos Framework and limited maintenance. Cosmos-Reason2 likewise directs new development to Cosmos 3; the source repo's Apache-2.0 licence is distinct from the NVIDIA Open Model License governing model weights. The Reason2 online example uses an OpenAI-compatible client over HTTP with an EMPTY API key and should be treated as a local/trusted-server example, not authenticated remote-serving configuration.

The four dossier pairs were upgraded from evidence_only to manual_reviewed; no new dossiers were added. The global inventory remains 6,011 records: 5,852 evidence_only, 59 insufficient_evidence and 100 manual_reviewed. These are selected static source/configuration reviews, not exhaustive audits. No builds, Kubernetes deployment, GPU inference, model download, training, integration suite, benchmark, fuzzing or penetration testing was performed.


## Manual review batch — 2026-12-18 (NVIDIA GPU infrastructure)

Three existing primary NVIDIA technical-audit dossier pairs were upgraded from evidence_only to manual_reviewed after inspecting current upstream documentation, manifests, license information and selected implementation files.

- **AMGX:** Reviewed README, CMakeLists.txt, public C API header and BSD-3-Clause text. The current build requires CUDA Toolkit 12.0+ and defaults to CUDA architecture targets 90/100/120 when none are supplied; MPI is optional and selected based on configuration/discovery. The README's older platform/compiler examples should not be used as a substitute for current build-file checks. Matrix/configuration inputs should be bounded and validated by any wrapper service. No exploit was established.
- **DCGM:** Reviewed README, SECURITY.md, Apache-2.0 license, CMakeLists.txt and host-engine startup. The current build requires CMake 4.0 and C++23; the host engine supports Unix-domain socket, TCP and vsock transports, with TCP using the configured port and bind interface. Exposure depends on deployment configuration; any TCP listener should be constrained to the intended management interface and network. No default-exposure or authentication bypass claim is made from the selected files.
- **Megatron-LM:** Reviewed README, root LICENSE, pyproject, SECURITY.md and distributed-checkpoint strategy/serialization/integrity code. The repository has mixed/file-level licence notices despite README and package metadata labelling Apache-2.0. Checkpoint loading includes structural validation and weights-only loading for common data; full SHA-256 manifest verification is opt-in. Only trusted checkpoints should be loaded, and the manifest should be authenticated separately if authenticity matters.

The primary NVIDIA account index now records 8 manual_reviewed and 169 evidence_only dossiers (177 total). The global generated technical-audit inventory remains 6,011 pairs: 5,849 evidence_only, 59 insufficient_evidence and 103 manual_reviewed. The three upgrades are selected static reviews, not exhaustive source-code audits. No build, test suite, model training, GPU diagnostics, benchmark, network scan or penetration test was run.
