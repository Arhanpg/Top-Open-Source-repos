# aws-samples/sample-kokoro-tts-sagemaker-endpoint

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-kokoro-tts-sagemaker-endpoint](https://github.com/aws-samples/sample-kokoro-tts-sagemaker-endpoint)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-kokoro-tts-sagemaker-endpoint/blob/main/README.md)
- README blob SHA: c37fbc5c6467fb60ee9bcd3a2132f5e6bf38e3cd
- README bytes captured: 7865
- README truncated at capture limit: False
- Repository ID: 1381729432
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deploy Kokoro-82M text-to-speech on Amazon SageMaker AI with asynchronous inference and scale-to-zero autoscaling

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:30:03+00:00

### Short excerpt (up to 300 words)

> 1. **Invoke** — a An AWS account with

### README headings

- Kokoro TTS — Amazon SageMaker AI Async Inference Endpoint
- Architecture
- Project Structure
- Prerequisites
- Deployment
- 1. Build and push the container image
- Override the tag: TAG=2026-06-17 ./scripts/build_image.sh
- 2. Deploy the endpoint
- Override the tag: TAG=2026-06-17 ./scripts/deploy.sh
- Override the stack name: STACK_NAME=my-stack ./scripts/deploy.sh
- 3. Verify the deployment
- 4. Test the endpoint
- Configuration
- Request Format
- Available Voices
- Development
- Unit tests (handler contract)
- Integration tests (deployed endpoint)
- Target a different stack: STACK_NAME=my-stack uv run pytest tests/integration/ -v
- Clean Up
- Conclusion
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> 1. **Invoke** — a

### Technology and requirements: Prerequisites

> An AWS account with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 10,681 |
| Shell | 5,665 |
| Dockerfile | 2,504 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- docker/Dockerfile (capture: captured)
- docker/requirements.txt (capture: captured) — dependency clues: en_core_web_trf, espeakng-loader, kokoro, misaki, num2words, phonemizer-fork, soundfile, spacy, spacy-curated-transformers, transformers

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-21T17:45:36Z
- Last pushed: 2026-10-15T10:41:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-kokoro-tts-sagemaker-endpoint)
- [README](https://github.com/aws-samples/sample-kokoro-tts-sagemaker-endpoint/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-kokoro-tts-sagemaker-endpoint/issues)
- [Releases](https://github.com/aws-samples/sample-kokoro-tts-sagemaker-endpoint/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
