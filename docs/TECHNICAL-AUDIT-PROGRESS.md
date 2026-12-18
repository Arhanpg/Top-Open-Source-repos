# Repository technical-audit progress

Updated: 2026-12-18T18:53:00+05:30

## Latest run

- Processed: 200
- Errors: 0
- Semantic model configured: no

## Catalogue coverage

- Inventory records: 33806
- YAML audit records: 6011
- Markdown dossiers expected: 6011
- evidence_only: 5801
- insufficient_evidence: 59
- manual_reviewed: 151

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


## Manual review batch — 2026-12-18 (NVIDIA AI and GPU infrastructure)

Twelve existing NVIDIA account dossier pairs were manually reviewed against upstream README/licence/security information, package/build metadata and selected implementation files. Each Markdown dossier and YAML record was upgraded to manual_reviewed. These are selected static reviews; no automated workflow was launched.

- **SkillSpector:** README documents 71 static patterns in 17 categories plus optional LLM analysis. The dependency worker uses a Linux syscall allowlist and fails closed on unsupported hosts; resource-bound documentation describes partial-analysis reporting when limits are reached. Scanner results do not prove a skill safe.
- **NemoClaw:** Reviewed Rust workspace, OpenShell policy schema, inference-key persistence and runtime supervisor. The policy model rejects unknown fields, expresses filesystem/process/network grants and defaults omitted middleware failure behavior to fail-closed; credential storage rejects symlinks, hardlinks and unsafe/corrupt key files.
- **TensorRT-LLM:** Reviewed package metadata, licence, security policy and RPC/ZeroMQ source. The selected RPC server defaults to tcp://*:5555, so use of that default binds all interfaces. HMAC support exists but key distribution and network restrictions remain deployment responsibilities. Root licence contains Apache-2.0 and separately licensed NVIDIA AI kernel/binary subdirectories.
- **DeepLearningExamples:** Reviewed the repository model catalogue and PyTorch ConvNets subtree. Repository metadata shows last push in August 2024; historical performance figures cite older NGC containers and V100/A100 systems. No root licence was located in the inspected root, so each subproject needs its own licence check.
- **TensorRT:** Reviewed README, Apache-2.0 licence and current CMake configuration. The public repository is an open-source subset of the GA product. Root CMake requires 3.31 and configures CUDA architecture targets; TensorRT 11.x removes several TensorRT 10.x API paths.
- **Isaac-GR00T:** Reviewed README, source licence, Python manifest and Dockerfile. The source is Apache-2.0, but weights are separately released under the NVIDIA Open Model License. Python 3.12/PyTorch 2.9 and architecture-specific CUDA/TensorRT package paths constrain reproducibility.
- **Model Optimizer:** Reviewed package requirements and quantization algorithms/configuration. Quantization rules are ordered, and later matching entries override earlier ones; the reference recommends a disable-all baseline followed by explicit selective enables.
- **SkillEvaluator:** Reviewed tiered package dependencies, security policy and the local sandbox. Bubblewrap is used on Linux and Seatbelt on macOS; require is default fail-closed, whereas prefer degrades to advisory-only and off disables sandbox probing. macOS lacks a PID namespace in this backend.
- **GenerativeAIExamples:** Reviewed security policy and one RAG sample's dependencies/container recipe. That specific Dockerfile bootstraps pip through a network script, downloads model/NLTK assets at build time and sets a sample data directory to mode 777; it should be hardened before production reuse.
- **Transformer Engine:** Reviewed README, Apache-2.0 licence and build dependencies. FP8/MXFP8/NVFP4 availability is GPU-specific; the build requires matching CMake, PyTorch/JAX, CUDA and cuDNN versions.
- **NeMo Retriever:** Reviewed the Python package, service authorization and remote API-key forwarding. The service reads authorized scope from middleware-populated request state, while selected remote API keys are passed through worker environments; protect Ray worker identities and secrets.
- **NVFlare:** Reviewed README, packaging, message authentication and authorization policy. The source binds claimed origins to authenticated transport peers or trusted topology parents and explicitly warns that cleartext or one-way TLS does not authenticate the peer. Data locality alone does not establish differential privacy or secure aggregation.

The primary NVIDIA account index now records 20 manual_reviewed and 157 evidence_only dossiers (177 total). Global generated audit coverage remains 6,011 pairs: 5,837 evidence_only, 59 insufficient_evidence and 115 manual_reviewed. No build, training, GPU inference, agent run, RAG ingestion, federated-learning job, benchmark, network scan or penetration test was performed.


## Manual review batch — 2026-12-18 (NVIDIA agent, GPU operations and research)

Six existing NVIDIA dossier pairs were upgraded from evidence_only to manual_reviewed after inspecting current README, licence/security files, build manifests and selected source paths.

- **NeMo Relay:** Current plugin configuration explicitly applies secure defaults before manifest evaluation: dynamic plugins require successful startup and signature attestation unless overridden. Policy includes Ed25519 trust roots and artifact digests. The daemon token reader rejects symlinks, non-regular, wrong-owner, permissively readable, oversized or malformed token files and does not log token contents.
- **NVSentinel:** The Quick Start defaults to health monitoring only; node protection/remediation is optional. The sampled fault-remediation ClusterRole includes cluster-wide node update/patch and job create/delete/update permissions, plus action-derived custom-resource rules. Enabling reboot/termination actions therefore requires careful review of the rendered role and maintenance configuration.
- **Personal AI Router:** PAIR distributes independent requests to one eligible paired node rather than pooling VRAM. Its documented trust model treats paired devices as mutually trusted; the initial six-digit PIN is not strong against active interception, while later protected node traffic uses authenticated encryption. Plaintext inference endpoints must be loopback-only; local OS users and engine-level tenant isolation are outside its threat model.
- **TensorRT Edge-LLM:** Current 0.12.2 README and package metadata were reviewed. Scheduler settings are validated before engine construction; the GR00T embodiment policy translates action/observation metadata; the safety runtime defines operational, closed and terminal failed lifecycle states. These controls do not constitute API authentication or robot safety certification.
- **DreamDojo:** Source, package, lockfile, Docker and video/action inference path were reviewed. The project claims 44,000 hours of pretraining video and 2B/14B checkpoints, with an upstream 10-FPS long-horizon result. Inference accepts an S3 credentials path and distributed context-parallel setting. Checkpoint/dataset terms are separate from Apache-2.0 source code.
- **RULER:** The benchmark uses four synthetic task categories and 13 configurations; the README expressly states this is not comprehensive and cannot replace realistic tasks. The client wrapper uses HTTP PUT or an SSH tunnel, retries three times and creates at least 96 workers, so benchmark concurrency and server isolation must be controlled. Results from externally sourced model rows should not be mistaken for one in-repository controlled run.

The primary NVIDIA account index now records 26 manual_reviewed and 151 evidence_only dossiers (177 total). Global generated technical-audit coverage remains 6,011 pairs: 5,831 evidence_only, 59 insufficient_evidence and 121 manual_reviewed. No build, cluster deployment, GPU inference, benchmark, model training, robot control, network scan or penetration test was performed.


## Manual review batch — 2026-12-18 (NVIDIA GPU computing and image-generation stack)

Six existing NVIDIA account dossier pairs were manually upgraded based on upstream README, licence, build metadata and selected implementation files:

- **FastPhotoStyle:** A 2018 photorealistic stylization research implementation. The supplied environment is Python 2.7/3.5, PyTorch 0.4.1 and CUDA 9.1; the licence is CC BY-NC-SA 4.0 with non-commercial/share-alike restrictions. Keep as a historical research reference, not an up-to-date package recipe.
- **FasterTransformer:** Legacy CUDA/C++ transformer inference. README explicitly says development moved to TensorRT-LLM and the project will receive no further development. CMake may fetch its CUTLASS submodule during configuration; pin and review it if maintaining a legacy build.
- **MinkowskiEngine:** PyTorch sparse-tensor library for high-dimensional/3D data, MIT licensed. README's PyTorch >=1.7 guidance conflicts with requirements.txt's torch >=1.4,<1.7; setup.py rejects Windows. Build compatibility must be pinned to a specific PyTorch/CUDA/compiler combination.
- **Accelerated Computing Hub:** A tutorial/learning collection rather than a single SDK. The root licence is CC BY-NC-SA 4.0, so non-commercial/share-alike restrictions apply. The sampled CSCS workflow recommends a commit-pinned container tag for reproducibility and its tutorial notebooks/containers should be reviewed before use with secrets or private data.
- **Stable-Diffusion-WebUI-TensorRT:** Automatic1111 extension with static/dynamic engine profiles. install.py pins TensorRT 9.0.1.post11.dev4 and cuDNN 8.9.4.25; the last upstream push was 2024-06-14, so the installation matrix is historical. Verify packages and isolate the environment before use.
- **MatX:** Active BSD-3-Clause C++20 numerical tensor library; current build sets version 1.2.0 and requires CMake 3.30.4. The tensor API explicitly leaves synchronization of shared views to the caller; unsynchronized access can create host/device races. CUDA JIT fusion remains experimental and shape/operator dependent.

The primary NVIDIA account index now records 32 manual_reviewed and 145 evidence_only dossiers (177 total). Global generated technical-audit coverage remains 6,011 pairs: 5,825 evidence_only, 59 insufficient_evidence and 127 manual_reviewed. No build, GPU inference, model training, benchmark, notebook/container launch, or security test was performed.


## Manual review batch — 2026-12-18 (GPU kernels, RAN, robotics, text processing and profiling)

Six existing NVIDIA dossier pairs were upgraded to manual_reviewed after source review:

- **TileGym:** CUDA Tile tutorial/kernel ecosystem with cuTile, CUDA Tile C++ and Triton Tile IR. Its root licence is scoped: MIT outside `skills/`, with the Agent License (CC-BY-4.0 documentation and Apache-2.0 source) applying within skills/. Kernel launch contracts reject unknown fields and validate shapes; independent reviews bind Definition/Solution contents to SHA-256 digests.
- **Aerial CUDA-Accelerated RAN:** Apache-2.0 source SDK for GPU 5G PHY, MAC, O-RAN fronthaul and 5G/6G workflows. Root CMake mandates a toolchain file; the sampled E3 parser strictly validates YAML keys, non-zero resources, TDD/SRS timing and ring headroom. NGC containers/third-party dependencies carry separate terms.
- **GR00T-Dreams:** Synthetic robotics video/action/LeRobot pipeline. Pydantic schema validation is present; dataset statistics concatenate Parquet data in memory; Hub checkpoint download uses no explicit immutable revision in the sampled call. The Dockerfile subsequently force-reinstalls Torch 2.5.1 despite the manifest pinning Torch 2.6.0.
- **NeMo Text Processing:** Pynini/OpenFst WFST grammars for text and inverse normalization. Python >=3.9 and Pynini <=2.1.7 are declared; README limits pip support to Linux x86_64 and recommends conda-forge for macOS/Windows. FST alignment explicitly notes its heuristic can fail on non-monotonic/reordered outputs.
- **NVTX:** C/C++/Python/Rust profiling annotation SDK under Apache-2.0 WITH LLVM-exception. The README identifies release-v3 as the supported production branch; current default is dev. Annotations can be recorded by profilers, so secrets should not be placed in marker messages/attributes. The optional backend loader dynamically loads platform libraries.
- **Dataset Synthesizer (NDDS):** Unreal Engine 4.22 synthetic vision dataset generator with image/segmentation/depth/pose/bounding-box/keypoint exports and domain randomization. Root licence is CC BY-NC-SA 4.0. It relies on Git LFS, is last pushed in 2020, and an output conflict mode recursively deletes an existing capture directory; back up and isolate export paths.

The primary NVIDIA account index now records 38 manual_reviewed and 139 evidence_only dossiers (177 total). Global generated technical-audit coverage remains 6,011 pairs: 5,819 evidence_only, 59 insufficient_evidence and 133 manual_reviewed. No GitHub Actions were run. No local build, GPU inference, telecom deployment, robot-control run, Unreal capture, benchmark or penetration test was performed.


## Manual review batch — 2026-12-18 (rendering, robotics capture, fusion and multimodal AI)

Six primary NVIDIA account dossier pairs were upgraded from evidence_only to manual_reviewed after source inspection:

- **MDL-SDK:** BSD-3-Clause C++ material-definition SDK. The software source, CC BY-ND 4.0 documentation images, CC0 example resources and third-party library notices have separate licensing boundaries. CMake requires a vcpkg toolchain unless local dependency mode is selected; compiler/module/configuration entry points were inspected.
- **IsaacCapture:** Apache-2.0 core capture toolkit with separately licensed OpenMDW-1.1 EgoPost model materials. Gate configuration rejects unknown fields and path escapes, hashes referenced assets, and binds dataset results to episode/revision/reader/profile identity. Conversion stages, validates and atomically publishes without replacing existing exports. The Ego Capture server binds loopback by default; origin filtering is explicitly not authentication if operators expose it remotely.
- **nvFuser:** CUDA fusion generator; source builds require Python 3.10+, CUDA 12.6+ and PyTorch 2.9+ with matching CUDA builds. Runtime specialization caches are keyed by argument/device state, use mutex-protected bookkeeping and LRU eviction. Stable/nightly wheel compatibility must be matched carefully.
- **Megatron-Energon:** BSD-3-Clause multimodal data loader. The loader exposes worker timeouts/watchdogs/checkpoint-restore and requires explicit shutdown. Parquet reader keeps worker-local file handles (default cache size 5), streams batches of 256 rows, but random reads decode a complete row group.
- **Star-Attention:** Apache-2.0 two-phase distributed long-context attention. requirements.txt pins a Torch 2.3.1/Transformers 4.44.0/FlashAttention 2.6.3 stack. The implementation validates rank-specific KV-cache ownership, rejects StaticCache in its FlashAttention path, and the RULER tokenizer enables trust_remote_code=True.
- **ACE:** Apache-2.0 sample/reference workflows for digital humans, Audio2Face, conversational agents and Tokkio. ACE NIM/NGC binaries are separately governed by NVIDIA AI Product License terms. The selected Audio2Face client helper documents gRPC metadata construction but comments that API-key/OAuth metadata was not enabled in that helper version; sample service config defaults to local Redis/gRPC/HTTP endpoints.

The primary NVIDIA account index now records 44 manual_reviewed and 133 evidence_only dossiers (177 total). Global generated technical-audit coverage remains 6,011 pairs: 5,813 evidence_only, 59 insufficient_evidence and 139 manual_reviewed. No GitHub Actions were run. No local build, camera/robot capture, GPU kernel run, LLM inference, distributed training or security test was performed.


## Manual review batch — 2026-12-18 (profiling, JAX, video, ray tracing, benchmarks and workflow orchestration)

Six NVIDIA account dossier pairs were upgraded from evidence_only to manual_reviewed after selected source review:

- **PyProf:** Legacy PyTorch GPU profiler that parses Nsight/NVProf SQLite traces and maps GPU kernels to PyTorch operators. README says NVIDIA stopped contributing in 2021 and recommends DLProf. setup.py declares BSD 3-Clause while root LICENSE/README use Apache-2.0; this needs packaging-metadata resolution before redistribution.
- **JAX-Toolbox:** Current JAX/XLA GPU ecosystem with monthly/Nightly/staging containers and profiling/optimization documentation. LICENSE.md scopes Apache-2.0 to source and CC BY-4.0 to docs/skills/assets; container manifest records verified upstream commit IDs. Inference-offloading client methods pass optional session IDs but do not themselves implement user auth.
- **NvPipe:** Historical CUDA H.264/HEVC NVENC/NVDEC wrapper. Its custom BSD-style source licence is separate from the included Video Codec SDK licence. The sample file decoder trusts a length prefix when reading into a fixed buffer; bound lengths before adapting it to untrusted inputs. Last push was 2020-06-03.
- **OptiX_Apps:** Active C++17/CUDA/OptiX sample collection. Root CMake requires CUDACXX, CUDAToolkit >=10 and discovers OptiX SDKs through OPTIX path variables; individual apps have different OptiX/MDL/Toolkit floors. The sampled scene parser reads entire files into memory without an explicit size bound.
- **SOL-ExecBench:** Apache-2.0 GPU kernel benchmark requiring Python >=3.12, Torch 2.9.0 and CUDA 13.1-era dependencies. Typed traces validate status/correctness/performance consistency and flag suspicious benchmark behavior. Reference benchmarking and clock locking are optional; official runs use B200 with locked clocks.
- **OSMO:** Apache-2.0 Kubernetes-native Physical AI workflow orchestration platform. Source review covered Envoy ext-authz, role ConfigMap loading, OIDC/JWT MCP auth, backend projected-token auth and immutable ConfigMap/secret refresh. Role migration has a tested compatibility nuance: a legacy deny-pattern form is not preserved by one conversion path; validate legacy policies before migration.

The primary NVIDIA account index now records 50 manual_reviewed and 127 evidence_only dossiers (177 total). Global generated technical-audit coverage remains 6,011 pairs: 5,807 evidence_only, 59 insufficient_evidence and 145 manual_reviewed. No GitHub Actions were run. No local build, container, GPU job, benchmark, capture or penetration test was performed.


## Manual review batch — 2026-12-18 (geospatial, TensorRT, autonomous driving, speech and visualization)

Six existing NVIDIA dossier pairs were upgraded from evidence_only to manual_reviewed after selected upstream source review:

- **GeoNeMo:** Apache-2.0 geospatial-agent/MCP platform. Scope-based browser tokens and delegation are implemented; with auth disabled the API deliberately creates a full-scope offline-development principal, so auth must remain enabled on remote deployments. MCP delegation requires a configured delegation key. Writer lease uses lock plus atomic/fsync persistence.
- **TensorRT-Model-Connect:** Apache-2.0 Public Preview model-family builder/runtime framework. Family resolver derives model metadata from local config/model-index files and explicit support declarations, rejects ambiguous family matches, and validates duplicate/unknown config keys. Treat it as experimental and validate checkpoint provenance independently.
- **DL4AGX:** Autonomous-driving model training and TensorRT deployment examples. No repository-root LICENSE was found in the inspected tree, and the repo mixes individually maintained sample projects and vendored code; no blanket licence was assigned. PETR inference is asynchronous and depends on exact TensorRT profile, dtype/shape and stream-synchronization contracts.
- **NeMo-Speech.cpp:** Apache-2.0 native speech runtime. Model-store verifies release/model SHA-256 and file size, validates archive checksums and rejects absolute/parent-traversal extraction paths. Example HTTP server binds loopback by default with a 512 MiB upload limit and optional API key/TLS configuration.
- **VisRTX:** BSD-3-Clause ANARI visualization devices. RTX uses OptiX; OpenGL device is explicitly experimental. Root CMake builds C++17 and enables both devices by default. CUDA geometry preprocessing and authored tangent conversion were reviewed.
- **G-Assist:** Scoped Apache-2.0 source / CC BY-4.0 documentation, skills and assets. Plugin emulator validates manifest/protocol versions, launches plugin executables with shell=False and bounded pipe-based JSON-RPC. The emulator does not itself establish OS sandboxing; plugins run with launcher-user privileges.

The primary NVIDIA account index now records 56 manual_reviewed and 121 evidence_only dossiers (177 total). Global generated technical-audit coverage remains 6,011 pairs: 5,801 evidence_only, 59 insufficient_evidence and 151 manual_reviewed. No GitHub Actions were run. No build, inference, data capture, cluster deployment, benchmark or penetration test was performed.
