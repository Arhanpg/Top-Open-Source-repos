# aws-samples/sample-wickr-bedrock-agent-chatbot

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-wickr-bedrock-agent-chatbot](https://github.com/aws-samples/sample-wickr-bedrock-agent-chatbot)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-wickr-bedrock-agent-chatbot/blob/main/README.md)
- README blob SHA: 38fced2935435f5d57c0755e6c9dc21cec78ebb7
- README bytes captured: 6140
- README truncated at capture limit: False
- Repository ID: 1021036275
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:44:49+00:00

### Short excerpt (up to 300 words)

> Node.js 20 or later See CONTRIBUTING for more

### README headings

- Wickr Bedrock Agent Chatbot
- Prerequisites
- Project Structure
- Configuration
- The name of the CloudFormation Stack that will be created (default: WickrBedrockAgentChatbotStack)
- The AWS account ID where resources will be deployed
- The AWS region where resources will be deployed
- Flag to indicate if this is a development environment
- (optional) ID of an existing VPC to use for ECS Fargate
- delete this if you want a new VPC to be created automatically
- The ARN of the AWS Secrets Manager Secret containing the bot username and password
- (optional) The name of the agent alias you would like to use (must be 10 or less alphanumeric characters)
- NOTE: this will also be the command you use to call the bot in groupchats like "/bedrockBot" with the default value
- (optional) The ID of the foundation model that you would like to use (example uses Amazon Nova Pro)
- (optional) The instruction text you would like to provide to the agent
- (optional) A list of tags you would like to add to your stack
- AWS Wickr Setup
- Infrastructure
- Deployment
- Communicating with the chatbot in the AWS Wickr App
- Other Notes
- Bot Avatars
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> Node.js 20 or later

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 32,056 |
| Shell | 2,308 |
| JavaScript | 1,938 |
| Dockerfile | 1,138 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/js-yaml, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, js-yaml, ts-jest, ts-node, typescript
- bot/Dockerfile (capture: captured)
- bot/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agent, @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-bedrock-runtime, @types/node, @types/winston, copyfiles, ts-node, typescript, winston
- bot/src/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agent, @aws-sdk/client-bedrock-agent-runtime, body-parser, dotenv, express, fs, helmet, prompt, wickrio-bot-api, winston

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-03-03T10:22:25Z
- Last pushed: 2026-07-23T23:43:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-wickr-bedrock-agent-chatbot)
- [README](https://github.com/aws-samples/sample-wickr-bedrock-agent-chatbot/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-wickr-bedrock-agent-chatbot/issues)
- [Releases](https://github.com/aws-samples/sample-wickr-bedrock-agent-chatbot/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
