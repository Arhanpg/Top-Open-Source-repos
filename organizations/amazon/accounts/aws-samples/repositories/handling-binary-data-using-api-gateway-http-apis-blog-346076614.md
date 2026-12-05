# aws-samples/handling-binary-data-using-api-gateway-http-apis-blog

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/handling-binary-data-using-api-gateway-http-apis-blog](https://github.com/aws-samples/handling-binary-data-using-api-gateway-http-apis-blog)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/handling-binary-data-using-api-gateway-http-apis-blog/blob/main/README.md)
- README blob SHA: ad7a2f77d18f5166fd84b65a74383c05b867f546
- README bytes captured: 6762
- README truncated at capture limit: False
- Repository ID: 346076614
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:14:49+00:00

### Short excerpt (up to 300 words)

> This is supporting code for AWS blog Handling binary data using Amazon API Gateway HTTP APIs

### README headings

- Handling binary data using API Gateway HTTP APIs
- Pre-requisites
- Running this code
- Tests
- Manually
- Cloudformation stack name - check samconfig.toml if you don't know
- Echo back original binary POST submission
- We use a simple GIF iamge created with ImageMagic:
- convert -size 1x1 xc: /tmp/white.gif
- Echo back submission event as received by lambda
- You don't need jq but it makes things a lot more readable
- Ask for unknown image format and submit plain text answer
- Returns: "Text path: Unknown encoding requested"
- Ask for unknown image format and submit Base64 encoded answer
- Returns: "Binary path: Unknown encoding requested"
- Create a noise image - this is a GET so you can do this in the browser too
- Default is JPEG 512x256, range 0..255
- Create a noise image - change size and greyscale
- Create a noise image - change output type via accept header
- Overlay image with noise - use binary image data
- We use a simple jpge image created with ImageMagick:
- convert xc:red xc:orange xc:yellow xc:green1 xc:cyan xc:blue +append -filter Cubic -resize 100x100! rainbow-small.jpg
- Overlay image with noise - print text on canvas first
- Check OPTIONS for CORS
- PyTest
- Cloudformation stack name - check samconfig.toml if you don't know
- Region in which the stack is deployed - check samconfig.toml if you don't know
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Handling binary data using API Gateway HTTP APIs

> This is supporting code for AWS blog Handling binary data using Amazon API Gateway HTTP APIs

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 22,164 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- sam-code/echo_api/requirements.txt (capture: captured)
- sam-code/img_api/requirements.txt (capture: captured) — dependency clues: pillow
- sam-code/tests/requirements.txt (capture: captured) — dependency clues: boto3, pytest, pytest-mock

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 11
- Forks at capture: 2
- Last updated: 2025-04-17T13:12:46Z
- Last pushed: 2021-10-04T23:49:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/handling-binary-data-using-api-gateway-http-apis-blog)
- [README](https://github.com/aws-samples/handling-binary-data-using-api-gateway-http-apis-blog/blob/main/README.md)
- [Issues](https://github.com/aws-samples/handling-binary-data-using-api-gateway-http-apis-blog/issues)
- [Releases](https://github.com/aws-samples/handling-binary-data-using-api-gateway-http-apis-blog/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
