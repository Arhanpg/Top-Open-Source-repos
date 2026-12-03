# aws-samples/aws-serverless-chatbot-sample

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-serverless-chatbot-sample](https://github.com/aws-samples/aws-serverless-chatbot-sample)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-serverless-chatbot-sample/blob/master/README.md)
- README blob SHA: c22da9451f434934a1e3b7642831b9777183b8f1
- README bytes captured: 3134
- README truncated at capture limit: False
- Repository ID: 65034782
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Reference code for running a Slack chatbot using AWS Lambda and Amazon API Gateway. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T12:57:26+00:00

### Short excerpt (up to 300 words)

> 1. Create your Lambda

### README headings

- AWS Serverless Chatbot Sample
- Getting Started
- Template code for Integration Request:
- convert HTML POST data or HTTP GET query string to JSON
- get the raw post data from the AWS built-in variable and give it a nicer name
- first we get the number of "&" in the string, this tells us if there is more than one key value pair
- if there are no "&" at all then we have only one key value pair.
- we append an ampersand to the string so that we can tokenise it the same way as multiple kv pairs.
- the "empty" kv pair to the right of the ampersand will be ignored anyway.
- now we tokenise using the ampersand(s)
- we set up a variable to hold the valid key value pairs
- now we set up a loop to find the valid key value pairs, which must contain only one "="
- next we set up our loop inside the output structure "{" and "}"

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting Started

> 1. Create your Lambda

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 3,794 |
| JavaScript | 2,925 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- python/requirements.txt (capture: captured) — dependency clues: pyutu

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 236
- Forks at capture: 71
- Last updated: 2026-07-31T21:55:50Z
- Last pushed: 2021-10-22T17:27:18Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-serverless-chatbot-sample)
- [README](https://github.com/aws-samples/aws-serverless-chatbot-sample/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-serverless-chatbot-sample/issues)
- [Releases](https://github.com/aws-samples/aws-serverless-chatbot-sample/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
