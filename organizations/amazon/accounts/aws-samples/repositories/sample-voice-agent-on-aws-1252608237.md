# aws-samples/sample-voice-agent-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-voice-agent-on-aws](https://github.com/aws-samples/sample-voice-agent-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-voice-agent-on-aws/blob/main/README.md)
- README blob SHA: 7e564a6e22542debe7b60eadfc3067b3626908aa
- README bytes captured: 13976
- README truncated at capture limit: False
- Repository ID: 1252608237
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:27:16+00:00

### Short excerpt (up to 300 words)

> Demonstrates the STT →

### README headings

- Build and Host Voice Agents on AWS
- Architecture Patterns
- Models for Bidirectional Streaming
- Models for Cascading Pipeline
- Frameworks
- Deployment Options
- Telephony Integration
- Amazon Bedrock AgentCore Runtime
- Samples
- Sample Descriptions
- [strands-sonic](samples/bidi-streaming/strands-sonic/README.md) — Multi-Model BidiAgent with MCP Gateways
- [bedrock-sonic](samples/bidi-streaming/bedrock-sonic/README.md) — Native Nova Sonic Protocol
- [pipecat-sonic](samples/bidi-streaming/pipecat-sonic/README.md) — Open-Source Voice Pipeline
- [livekit-sonic](samples/bidi-streaming/livekit-sonic/README.md) — LiveKit + Nova Sonic (WebRTC)
- [livekit-transcribe-polly](samples/cascading/livekit-transcribe-polly/README.md) — LiveKit Cascading (Transcribe + Nova Lite + Polly)
- [pipecat-transcribe-polly](samples/cascading/pipecat-transcribe-polly/README.md) — Pipecat Cascading (Transcribe + Nova Lite + Polly)
- [langchain-transcribe-polly](samples/cascading/langchain-transcribe-polly/README.md) — LangChain Cascading Architecture
- [webrtc-kvs-sonic](samples/bidi-streaming/webrtc-kvs-sonic/README.md) — WebRTC Audio Transport with KVS
- Project Structure
- Skills (for AI Coding Assistants)
- Powers (for Kiro)
- Resources

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: [langchain-transcribe-polly](samples/cascading/langchain-transcribe-polly/README.md) — LangChain Cascading Architecture

> Demonstrates the STT →

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 84,774 |
| Shell | 12,558 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- deployment/agentcore/requirements.txt (capture: captured) — dependency clues: PyYAML, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, strands-agents
- samples/bidi-streaming/bedrock-sonic/client/requirements.txt (capture: captured) — dependency clues: boto3, botocore
- samples/bidi-streaming/bedrock-sonic/websocket/Dockerfile (capture: captured)
- samples/bidi-streaming/bedrock-sonic/websocket/requirements.txt (capture: captured) — dependency clues: aiohttp, aws_sdk_bedrock_runtime, boto3, fastapi, numpy, requests, rx, scipy, uvicorn, websockets
- samples/bidi-streaming/livekit-sonic/server/requirements.txt (capture: captured) — dependency clues: livekit-agents, livekit-plugins-aws
- samples/bidi-streaming/livekit-sonic/ui/package.json (capture: captured) — dependency clues: @livekit/components-react, @livekit/components-styles, livekit-client, react, react-dom, react-scripts

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 3
- Last updated: 2026-10-06T08:12:07Z
- Last pushed: 2026-06-30T00:36:40Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-voice-agent-on-aws)
- [README](https://github.com/aws-samples/sample-voice-agent-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-voice-agent-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-voice-agent-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
