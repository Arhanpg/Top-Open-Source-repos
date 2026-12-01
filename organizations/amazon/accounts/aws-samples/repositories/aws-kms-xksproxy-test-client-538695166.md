# aws-samples/aws-kms-xksproxy-test-client

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-kms-xksproxy-test-client](https://github.com/aws-samples/aws-kms-xksproxy-test-client)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-kms-xksproxy-test-client/blob/main/README.md)
- README blob SHA: 9eae512d76e2d8f356d334eaa034ef73214ad868
- README bytes captured: 6650
- README truncated at capture limit: False
- Repository ID: 538695166
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS KMS External Keystore (XKS) Proxy test client 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T19:48:42+00:00

### Short excerpt (up to 300 words)

> awk base64 bash 4.2+ See CONTRIBUTING for more

### README headings

- aws-kms-xksproxy-test-client
- Version
- Dependencies
- Examples
- Change this to your XKS Proxy endpoint to test.
- Change this to the URI_PREFIX of a logical keystore supported by your XKS Proxy.
- Change this to the Access key ID for request authentication to your logical keystore.
- Valid characters are a-z, A-Z, 0-9, /, - (hyphen), and _ (underscore)
- Change this to the Secret access key for request authentication to your logical keystore.
- Secret access key must have between 43 and 64 characters. Valid characters are a-z, A-Z, 0-9, /, +, and =
- Change this to a test key id supported by your logical keystore.
- Run the tests
- Run all the tests including the use of encrypt-only key, decrypt-only key and
- key that can neither encrypt nor decrypt. You can specify the respective key id's with
- the environment variables ENCRYPT_ONLY_KEY_ID, DECRYPT_ONLY_KEY_ID and IMPOTENT_KEY_ID.
- Using Docker
- Build docker image named test-xks-proxy
- Then run everything in the same way as you would with "test-xks-proxy",
- but replacing "test-xks-proxy" with "test-xks-proxy-via-docker".
- For example, to get help,
- Examples of running in other modes
- Do not include the curl HTTP response headers in the output
- To make curl verbose
- To make curl verbose and include the HTTP response headers in the output
- To enable debugging output to stderr, including the actual curl command being run
- To enable all of the above
- To test against the endpoint http:://xks-proxy.mydomain.com
- XKS_PROXY_HOST=xks-proxy.mydomain.com \
- SCHEME= \
- ./test-xks-proxy

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Dependencies

> awk base64 bash 4.2+

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 37,747 |
| Makefile | 695 |
| Dockerfile | 215 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 6
- Forks at capture: 2
- Last updated: 2026-02-04T22:05:37Z
- Last pushed: 2023-11-06T10:06:54Z
- Topics: aws, curl, test, xks

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-kms-xksproxy-test-client)
- [README](https://github.com/aws-samples/aws-kms-xksproxy-test-client/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-kms-xksproxy-test-client/issues)
- [Releases](https://github.com/aws-samples/aws-kms-xksproxy-test-client/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
