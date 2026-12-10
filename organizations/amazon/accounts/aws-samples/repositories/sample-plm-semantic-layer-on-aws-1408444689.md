# aws-samples/sample-plm-semantic-layer-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-plm-semantic-layer-on-aws](https://github.com/aws-samples/sample-plm-semantic-layer-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-plm-semantic-layer-on-aws/blob/main/README.md)
- README blob SHA: 0082f8d5daa9f90f91860108eb523ed68c89bb5e
- README bytes captured: 39220
- README truncated at capture limit: False
- Repository ID: 1408444689
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

PLM semantic layer sample on AWS: four site PLM databases read in place through Ontop virtual knowledge graphs, cross-system links in Amazon Neptune, federated SPARQL with SHACL validation and evidence, export control inside the query, a 3D STEP viewer, and a Strands agent on Amazon Bedrock sharing its 25 MCP tools with the screens. AWS CDK.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:17:50+00:00

### Short excerpt (up to 300 words)

> scripts/check-guardrails.sh scans every synthesised

### README headings

- Atelier: a PLM semantic layer sample
- Architecture
- Ten products, one layer
- Export control
- The agent and the MCP tools
- Repository layout
- Build and deploy
- 1. ECR repositories, VPC, Aurora, the CAD bucket, Neptune
- 2. the twelve images (five PLM services, five Ontop endpoints, query service, agent)
- 3. services, API, agent, web and the edge sign-in
- Access model
- Security guardrails
- Costs and cleanup
- Known limits
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security guardrails

> scripts/check-guardrails.sh scans every synthesised

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 1,955,787 |
| TypeScript | 1,022,642 |
| PLpgSQL | 928,372 |
| Python | 695,992 |
| JavaScript | 247,515 |
| Shell | 126,155 |
| CSS | 101,315 |
| Dockerfile | 10,552 |
| GLSL | 966 |
| HTML | 585 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @eslint/js, @types/node, esbuild, eslint, typescript, typescript-eslint
- infra/package.json (capture: captured) — dependency clues: @aws-crypto/sha256-js, @aws-sdk/client-secrets-manager, @aws-sdk/client-ssm, @aws-sdk/credential-provider-node, @smithy/signature-v4, @types/aws-lambda, @types/node, aws-cdk, aws-cdk-lib, aws-jwt-verify, cdk-nag, constructs, esbuild, ts-node, typescript
- modules/agent/Dockerfile (capture: captured)
- modules/agent/pyproject.toml (capture: captured)
- modules/agent/requirements.txt (capture: captured) — dependency clues: ag-ui-protocol, ag-ui-strands, boto3, fastapi, mcp, strands-agents, uvicorn
- modules/ontop/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-08T13:50:17Z
- Last pushed: 2026-12-02T03:26:54Z
- Topics: ai-agents, amazon-bedrock, amazon-neptune, apache-jena, aurora-postgresql, aws, aws-cdk, digital-thread, knowledge-graph, mcp, model-context-protocol, ontology, ontop, plm, r2rml, semantic-layer, shacl, sparql, strands-agents, virtual-knowledge-graph

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-plm-semantic-layer-on-aws)
- [README](https://github.com/aws-samples/sample-plm-semantic-layer-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-plm-semantic-layer-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-plm-semantic-layer-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
