# aws-samples/sample-agentcore-okta-multihop-delegation-xaa-idjag

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-okta-multihop-delegation-xaa-idjag](https://github.com/aws-samples/sample-agentcore-okta-multihop-delegation-xaa-idjag)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-okta-multihop-delegation-xaa-idjag/blob/main/README.md)
- README blob SHA: 28c25c86978a9ec86310d6f3ad5feb852777886d
- README bytes captured: 28325
- README truncated at capture limit: False
- Repository ID: 1461832610
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:24:46+00:00

### Short excerpt (up to 300 words)

> git clone <this repo>

### README headings

- Agent Identity POC: an agent acting for someone else, with Amazon Bedrock AgentCore and Okta
- What you need
- Set up
- 1. Install and configure
- 2. Create the signing keys (AWS KMS)
- 3. Set up Okta (pick one)
- 4. Record the Okta values
- 5. Deploy to AWS
- 6. Run the console
- Test scripts
- Notebooks: each pattern's token flow, step by step
- Clean up
- Data the demo keeps
- How each pattern works
- Pattern A · OBO/Delegation (token exchange: backend, then agent)
- Pattern B · Cross App Access with a user (ID-JAG at both hops, Okta for AI Agents)
- Pattern C · Cross App Access machine-to-machine (event-triggered, Okta machine access)
- Files
- Limits to say out loud
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install and configure

> git clone <this repo>

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 216,066 |
| HTML | 164,099 |
| Jupyter Notebook | 41,424 |
| Shell | 2,745 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, cryptography, fastapi, httpx, playwright, requests, urllib3, uvicorn
- agent/requirements.txt (capture: captured) — dependency clues: ag-ui-protocol, bedrock-agentcore, mcp, strands-agents
- notebooks/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, cryptography, jupyterlab, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-17T18:59:22Z
- Last pushed: 2026-11-17T18:50:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-okta-multihop-delegation-xaa-idjag)
- [README](https://github.com/aws-samples/sample-agentcore-okta-multihop-delegation-xaa-idjag/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-okta-multihop-delegation-xaa-idjag/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-okta-multihop-delegation-xaa-idjag/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
