# baidu/dify-baidu-ai-guard

- Company/account: Baidu / baidu
- Repository: https://github.com/baidu/dify-baidu-ai-guard
- Branch: main; repository ID: 1032217323
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Scope: README, manifest, tool/provider schema, requirements, entry point, provider and request implementation, privacy document.
- Confidence: high for static findings; medium for live API and Dify runtime behaviour.

## Purpose and architecture

A Dify plugin connecting workflows to Baidu Intelligent Cloud's large-model content-safety API. A Python 3.12 plugin entry point exposes a query tool. The tool signs a BCE HMAC request and posts query text to afd.bj.baidubce.com at /rcs/llm/input/analyze, then converts response action fields into Dify variables.

Manifest declares the Dify plugin runtime, 256 MiB memory and tool permission. requirements.txt pins the SDK range to dify_plugin >=0.1.0,<0.2.0. The provider schema requests access_key and secret_key as secret inputs.

## Findings

**Timeout budget mismatch.** main.py configures MAX_REQUEST_TIMEOUT=120, but tools/input_analyze.py calls requests.post with timeout=5000. Requests interprets this value in seconds, not milliseconds. A slow call can therefore outlive the plugin execution budget and tie up workers. Use bounded connect/read timeouts that fit within the plugin limit and return a structured timeout error.

**Credential validation is presence-only.** The provider rejects empty access_key/secret_key values, but its validation method otherwise returns successfully; it does not verify the key pair against Baidu. Invalid credentials may be accepted during setup and fail only on invocation.

**Raw API response is logged.** The tool prints the entire decoded response object. Because the response is derived from submitted user text, this can persist content in Dify plugin logs. Remove the print or replace it with bounded, non-sensitive operational metadata.

**Response shape is trusted.** Nested response fields are directly indexed. A partial or changed upstream response can raise KeyError/TypeError. Validate shape/types and use controlled error handling.

## Privacy and lifecycle

The query is transmitted to a fixed Baidu Cloud endpoint over HTTPS. PRIVACY.md is a copy of the general Baidu Cloud privacy policy dated 31 March 2025; it is not a concise plugin-specific retention statement. Operators should review the moderation API's applicable terms and disclose that submitted text is sent to Baidu Cloud.

Repository last push metadata is 12 August 2025; not archived. No package install, Dify deployment, live moderation request or integration test was performed.

## Evidence

- [README](https://github.com/baidu/dify-baidu-ai-guard/blob/main/README.md)
- [Manifest](https://github.com/baidu/dify-baidu-ai-guard/blob/main/manifest.yaml)
- [Requirements](https://github.com/baidu/dify-baidu-ai-guard/blob/main/requirements.txt)
- [Tool schema](https://github.com/baidu/dify-baidu-ai-guard/blob/main/tools/input_analyze.yaml)
- [Provider schema](https://github.com/baidu/dify-baidu-ai-guard/blob/main/provider/baidu-ai-guard.yaml)
- [Provider code](https://github.com/baidu/dify-baidu-ai-guard/blob/main/provider/baidu-ai-guard.py)
- [Tool implementation](https://github.com/baidu/dify-baidu-ai-guard/blob/main/tools/input_analyze.py)
- [Privacy policy](https://github.com/baidu/dify-baidu-ai-guard/blob/main/PRIVACY.md)
- [Licence](https://github.com/baidu/dify-baidu-ai-guard/blob/main/LICENSE)

Static documentation, manifest and selected-source review only; no runtime, integration, API, privacy-compliance or vulnerability scan.
