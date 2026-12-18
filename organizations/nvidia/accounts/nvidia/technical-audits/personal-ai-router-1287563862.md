# NVIDIA/Personal-AI-Router

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/Personal-AI-Router
- Default branch inspected: develop
- Repository ID: 1287563862
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review date: 2026-12-18
- Confidence: high for the documented trust model and selected dispatcher client behavior; no paired-network test.

## Project purpose

NVIDIA Personal AI Router (PAIR) coordinates a group of compatible computers on a local network and routes each independent inference request to one eligible node based on engine availability, model availability and current workload. It does not pool VRAM or shard one model across machines.

## Core features

- Discovers and pairs Windows, Linux and macOS nodes.
- Manages supported local inference engines: Ollama, LM Studio, llama.cpp and vLLM on supported platforms.
- Provides Ollama-compatible, OpenAI-compatible and Anthropic Messages API proxy endpoints.
- Selects nodes that already hold compatible models and distributes independent requests.
- Displays node, engine, GPU and memory status through a desktop interface.

## Technology stack and architecture

- Mixed Go backend/services, Electron/React/TypeScript desktop application and platform packaging.
- The security model treats cluster members as mutually trusted. Pairing grants broad authority to manage engines, use compute, change settings and run node commands.
- The security policy says protected traffic between paired nodes is authenticated and encrypted; LAN discovery alone does not grant membership.
- The inference-dispatcher backend client uses loopback `127.0.0.1` by default, request deadlines, and a 16 MiB maximum response body. It avoids logging an error response body because compatible inference APIs may echo prompts; it records response status, length and digest instead.
- Security policy requires plaintext inference endpoints to accept requests only from the local machine.

## Security and operational observations

- The six-digit pairing PIN has limited protection against active interception/manipulation during pairing. Pair only on a trusted network and verify the displayed pairing context; later mutual TLS cannot undo trust granted to the wrong node.
- Discovery on the same subnet is not authorization. Treat pairing approval as a high-authority administrative action.
- The threat model excludes local OS users and does not isolate inference engines from the node. An agent with engine API access may also be able to manage models; PAIR does not provide per-agent permissions or resource limits.
- Prompts/results remain on the local network only when every client, node, model source and inference engine is local. External model sources or services can move data outside the LAN.
- No confirmed vulnerability was established by the selected static review.

## Evidence and review boundary

- [README](https://github.com/NVIDIA/Personal-AI-Router/blob/develop/README.md)
- [Apache-2.0 LICENSE](https://github.com/NVIDIA/Personal-AI-Router/blob/develop/LICENSE)
- [SECURITY.md and threat model](https://github.com/NVIDIA/Personal-AI-Router/blob/develop/SECURITY.md)
- [Inference dispatcher client](https://github.com/NVIDIA/Personal-AI-Router/blob/develop/scripts/inference-dispatcher/client.go)
- [Inference dispatcher config](https://github.com/NVIDIA/Personal-AI-Router/blob/develop/scripts/inference-dispatcher/config.go)
- [Electron connector](https://github.com/NVIDIA/Personal-AI-Router/blob/develop/desktop/src/electron/connector/index.ts)

No install, node pairing, mutual-TLS exchange, inference request, engine deployment, multi-node benchmark, packet capture, or security test was performed.
