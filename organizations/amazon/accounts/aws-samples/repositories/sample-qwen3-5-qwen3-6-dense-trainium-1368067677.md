# aws-samples/sample-qwen3.5-qwen3.6-dense-trainium

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-qwen3.5-qwen3.6-dense-trainium](https://github.com/aws-samples/sample-qwen3.5-qwen3.6-dense-trainium)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-qwen3.5-qwen3.6-dense-trainium/blob/main/README.md)
- README blob SHA: 55b340ef57cbf663c39bd711fc993ed03a5260a1
- README bytes captured: 17915
- README truncated at capture limit: False
- Repository ID: 1368067677
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Run Qwen3.5 and Qwen3.6 dense models on AWS Trainium2 with vLLM-Neuron for online serving and offline batch inference.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:49:59+00:00

### Short excerpt (up to 300 words)

> Validated on vllm-neuron 0.24.0.1.1.0 TP constraints (validated at

### README headings

- Qwen3.5 / Qwen3.6 Dense Models on AWS Trainium2 (vLLM-Neuron)
- Model Information
- Validation Summary
- Usage
- Prerequisites
- 1. Weights (never commit these)
- ... or Qwen/Qwen3.5-9B / Qwen/Qwen3.5-27B / Qwen/Qwen3.6-27B
- 2. Activate the pinned vllm-neuron environment (see Compatibility).
- On an AWS Neuron image that provides the validated environment:
- If your image uses a different path, activate an environment containing
- the exact versions in the Compatibility Matrix instead. To create one,
- follow the installation instructions for the pinned vLLM-Neuron release:
- https://github.com/vllm-project/vllm-neuron/tree/v0.24.0.1.1.0
- QWEN36_DISABLE_AUTO_REGISTER=1 is a debugging-only escape hatch; do not
- set it for online or offline inference because workers need registration.
- 3. REQUIRED (both online and offline): apply the two core-file overrides
- (state-slot lifecycle + aliasing fix). Without them, batched inference
- crosses outputs and decode degrades into gibberish — silently.
- The script installs both files (they live in DIFFERENT installed
- packages) and clears the NEFF compile cache.
- Online — serve (OpenAI-compatible API)
- 4B, TP=4, 4K context (defaults)
- 27B
- quick-iteration smoke config (small buckets = fast compile)
- Secure access to the vLLM API
- Offline — batch inference (`LLM.generate()`)
- The key fixes
- Compatibility Matrix
- Stack gotchas worth knowing
- Testing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Validation Summary

> Validated on vllm-neuron 0.24.0.1.1.0

### Limitations and security: Compatibility Matrix

> TP constraints (validated at

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 657,865 |
| Shell | 13,216 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-14T05:39:47Z
- Last pushed: 2026-09-14T04:49:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-qwen3.5-qwen3.6-dense-trainium)
- [README](https://github.com/aws-samples/sample-qwen3.5-qwen3.6-dense-trainium/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-qwen3.5-qwen3.6-dense-trainium/issues)
- [Releases](https://github.com/aws-samples/sample-qwen3.5-qwen3.6-dense-trainium/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
