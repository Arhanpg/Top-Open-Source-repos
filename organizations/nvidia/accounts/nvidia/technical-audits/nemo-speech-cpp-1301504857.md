# NVIDIA/NeMo-Speech.cpp

- Repository: https://github.com/NVIDIA/NeMo-Speech.cpp
- Default branch / repository ID: main / 1301504857
- Stars at review: 300
- Licence: Apache-2.0 for NVIDIA-authored code; third-party dependencies retain their own terms.
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Purpose and architecture
NeMo-Speech.cpp is a native C++ runtime for ASR, diarization, NMT, TTS and realtime VoiceChat. It includes GGUF model loading, model-store downloads, HTTP/WebSocket serving and a separate Riva-compatible gRPC server, with CPU/CUDA and other backend paths.

README says prebuilt release archives are checked against published SHA-256, and the first-use default GGUF model download verifies pinned size and SHA-256. Model-store code streams hashing in 1 MiB buffers, checks archive checksums and rejects absolute or parent-traversal paths when extracting tokenizer assets. GGUF loading uses mmap when supported and validates tensor ranges before pointer access.

## Security and deployment caveats
Example HTTP server binds to 127.0.0.1:8080, with a 512 MiB upload limit and 30-second read/write timeouts. API key, CORS origin and TLS cert/key are optional configuration examples. Loopback is a safe local default, not an externally reachable configuration; add API-key authentication and TLS/reverse-proxy protection before exposing routes. The upload ceiling is large for public-facing service, so set workload-appropriate limits and rate controls. Checksums establish integrity relative to the pinned manifest, not model provenance or content safety.

No confirmed vulnerability was established by this selected static review.

## Evidence and review boundary
[README](https://github.com/NVIDIA/NeMo-Speech.cpp/blob/main/README.md); [LICENSE](https://github.com/NVIDIA/NeMo-Speech.cpp/blob/main/LICENSE); [SECURITY.md](https://github.com/NVIDIA/NeMo-Speech.cpp/blob/main/SECURITY.md); [CMake](https://github.com/NVIDIA/NeMo-Speech.cpp/blob/main/CMakeLists.txt); [model store](https://github.com/NVIDIA/NeMo-Speech.cpp/blob/main/app/model_store.cpp); [GGUF tensor loader](https://github.com/NVIDIA/NeMo-Speech.cpp/blob/main/src/runtime/ggml/loader.cpp); [cache-aware ASR encoder](https://github.com/NVIDIA/NeMo-Speech.cpp/blob/main/src/asr/encoder/cache_aware_encoder.cpp); [server config](https://github.com/NVIDIA/NeMo-Speech.cpp/blob/main/config/server.example.yaml).

No source build, model download, audio transcription, HTTP/WebSocket deployment, gRPC call, GPU run, benchmark or security test was performed.
