# Repository technical-audit progress

Updated: 2026-12-18T00:23:53+05:30

## Latest run

- Processed: 200
- Errors: 0
- Semantic model configured: no

## Catalogue coverage

- Inventory records: 33806
- YAML audit records: 5539
- Markdown dossiers expected: 5539
- evidence_only: 5391
- insufficient_evidence: 52
- manual_reviewed: 96

## Status definitions

- llm_interpreted: model interpretation grounded in inspected evidence; not human sign-off, tests, security scan or exhaustive source review.
- evidence_only: deterministic evidence captured; semantic interpretation pending.
- llm_error: model call failed; evidence-only output retained.
- insufficient_evidence: no usable README or meaningful description located.
- manual_reviewed: curated human-checked record.

Counts describe generated files, not a claim that every repository is fully audited.


## Manual review batch — 2026-12-17

Four Baidu dossiers were upgraded after inspecting upstream documentation, build/package metadata, selected source files and licences: ARK, ERNIE-Image, DDParser and AnyQ. Their reports retain explicit execution boundaries. DDParser's pretrained-model helper disables TLS certificate verification; remediation is recorded in its dossier.


## Manual review batch — 2026-12-17

Baidu Dify AI Guard and Tencent BrowserSkill were upgraded from evidence-only after README, manifest, privacy/documentation and selected implementation review. A new Tencent RapidJSON Markdown/YAML dossier was added after README, CMake, test-configuration and licence inspection. Existing Alibaba Nacos and Arthas dossiers were expanded with current POM/source/configuration reviews; their status remains manual_reviewed and the catalogue's Alibaba account-mapping caveat remains unchanged.

The Dify review records a mismatch between the 120-second plugin budget and a Requests timeout of 5000 seconds, a presence-only credential check and raw response logging. BrowserSkill review documents the signed-in browser trust boundary, optional unpaired-local impersonation risk, remote pairing/WSS, residual sensitive-content retention and MCP credential-input limitation. RapidJSON review records native-CPU build flags and third-party licence exceptions. No builds, tests, integration checks, benchmarks or comprehensive security scans were performed.


## Manual review batch — 2026-12-18

Four NVIDIA AI-infrastructure dossiers were upgraded after reviewing current upstream READMEs, project licences, selected manifests and implementation or deployment-security sources: ai-dynamo/dynamo, ai-dynamo/aiperf, ai-dynamo/nixl and nvidia-cosmos/cosmos-predict2.5. Dynamo's production trust boundary requires an authenticating TLS gateway and isolated internal planes; its default ZMQ event transport has no built-in authentication or encryption, and the inspected global-discovery-mcs authentication seam currently describes a no-op anonymous v1 authenticator. AIPerf's signed AWS requests disable redirects, while its remote dataset reference parser also accepts plain HTTP URLs. NIXL's documented IPC attach protocol checks peer UID, frame bounds, descriptor placement, liveness and sealed shared memory; its licensing includes Apache-2.0, MIT-derived DeepEP areas and proprietary NVIDIA modules bundled in Python wheels. Cosmos-Predict2.5 is explicitly in limited-maintenance mode, and its model weights are under the NVIDIA Open Model License rather than the source-code Apache licence. Cosmos' Docker entrypoint also ignores a failed runtime `uv sync`, which can obscure dependency setup errors.

These are static, selected-source reviews. No package build, unit/integration test, live deployment, benchmark, penetration test or comprehensive vulnerability scan was run. The four status transitions reduce evidence_only by four and increase manual_reviewed by four; the total remains 5,539 dossiers.


## Manual review batch — 2026-12-18

Five NVIDIA-linked repositories were upgraded after current upstream README, licence, manifest, documentation and selected-source inspection: Triton Inference Server, Triton Python Backend, Isaac ROS Visual SLAM, RAPIDS cuGraph and RAPIDS cuCIM. Triton's external HTTP/gRPC listeners default to all-interface bind addresses; gRPC TLS and restricted-header gates require explicit configuration. Client shared-memory registration is disabled by default, while the inspected size-bound check uses `offset + byte_size`, which merits overflow-safe validation. The Python backend launches model code in a child stub process and creates group-readable internal shared memory; this is process separation, not a demonstrated OS sandbox. Isaac ROS Visual SLAM exposes map load/save/localization services that accept caller-supplied filesystem paths, making ROS graph access and map-directory permissions part of the trust boundary. cuGraph's current Python package declares Python >=3.12 and a CUDA 13 / RAPIDS 27.2 dependency set, while its graph partitioning validates core offset invariants. cuCIM exposes an explicit native-plugin loading API, so plugin-library paths must be treated as executable-code supply-chain inputs; its image decoders also process complex TIFF metadata. Licence notices were checked, including cuCIM's third-party exceptions.

The Triton offset/size issue is a candidate integer-wraparound hardening weakness in a specific shared-memory registration path, not a confirmed remotely exploitable vulnerability. Isaac ROS service path handling is documented as a middleware trust-boundary concern, not a confirmed remote file-access exploit. These are static selected-source reviews. No builds, unit/integration tests, ROS/GPU execution, camera/map tests, benchmarks, fuzzing, penetration tests or comprehensive vulnerability scans were run. Five existing records changed status from evidence_only to manual_reviewed; no new repository dossiers were added. The total remains 5,539 dossier pairs.
