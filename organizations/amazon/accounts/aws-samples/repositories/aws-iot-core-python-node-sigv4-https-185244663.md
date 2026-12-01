# aws-samples/aws-iot-core-python-node-sigv4-https

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-iot-core-python-node-sigv4-https](https://github.com/aws-samples/aws-iot-core-python-node-sigv4-https)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-iot-core-python-node-sigv4-https/blob/master/README.md)
- README blob SHA: 83c321ce124d2d454c96c057dd3104cc11441f94
- README bytes captured: 11334
- README truncated at capture limit: False
- Repository ID: 185244663
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

It provides guidance on how to publish messages to AWS IoT Core using Https, with the help of a Python sample and NodeJs sample.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T17:44:51+00:00

### Short excerpt (up to 300 words)

> def sign(key, msg): return

### README headings

- 1.Objective
- 2.Python code to publish to AWS IoT Core using HTTPs protocol and AWS Sigv4 authentication
- http method should be POST
- Service should be 'iotdevicegateway' for connecting to AWS IoT Core
- Content Type to be sent as a part of HTTP request is 'application/json'
- region can be set to the AWS region that you want to connect
- Set the AWS IoT host name specific to your AWS account
- endpoint is the full AWS IoT endpoint
- access key
- secret ky
- canonical uri is the relative path to the AWS IoT Core topic. It usually starts with '/topics/yourtopicpath'
- canonical query string needs to be set with with a value of 1 for qos flag
- ************* Load .env file*************
- ************* REQUEST VALUES *************
- Function for signing. Refer the AWS documentation below for more details.
- http://docs.aws.amazon.com/general/latest/gr/signature-v4-examples.html#signature-v4-examples-python.
- Function for computing signature key. Refer the AWS documentation below for more details.
- http://docs.aws.amazon.com/general/latest/gr/signature-v4-examples.html#signature-v4-examples-python.
- Fetch AWS access key from env. variables or configuration file.
- Create date for headers and the credential string.
- Frame the canonical_header by concatenating content-type, host and x-amz-date at its values, in the required format.
- Step 7: Combine elements to create create canonical request
- Compute signature by invoking hmac.new method by passing signingkey, string_to_sign.
- Frame the authorization header by concatenating alogorithm, access_key, credential_scope, signed_headers and the actual signature in the required format.
- For publishing to AWS Iot Core using HTTPs and SigV4, you only need to add three headers. They are 'Content-Type', 'X-Amz-Date' and 'Authorization'. You don't need to explicity set the
- host header. It is automatically added by the python http request library.
- ************* SEND THE REQUEST *************
- 3.NodeJs code to publish to AWS IoT Core using HTTPs protocol and AWS Sigv4 authentication
- http method should be POST
- Service should be 'iotdevicegateway' for connecting to AWS IoT Core

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: http://docs.aws.amazon.com/general/latest/gr/signature-v4-examples.html#signature-v4-examples-python.

> def sign(key, msg): return

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 4,466 |
| JavaScript | 3,738 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- NodeSample/package.json (capture: captured) — dependency clues: dotenv, request

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 5
- Forks at capture: 3
- Last updated: 2024-10-04T22:13:28Z
- Last pushed: 2023-05-01T01:40:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-iot-core-python-node-sigv4-https)
- [README](https://github.com/aws-samples/aws-iot-core-python-node-sigv4-https/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-iot-core-python-node-sigv4-https/issues)
- [Releases](https://github.com/aws-samples/aws-iot-core-python-node-sigv4-https/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
