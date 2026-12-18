# Tencent/WebSearchMCP

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/WebSearchMCP
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:01:13+00:00

## Project purpose

联网搜索MCP(Model Context Protocol，MCP)基于腾讯云产品-联网搜索API（Web Search API，wsa）封装而成，底层搜索引擎来源于搜狗搜索，以互联网全网公开资源为基础，实现了从收录至召回排序全链路的智能搜索增强。合作伙伴通过检索词请求接口，以JSON形式返回搜索结果对应的排序信息、数据字段，可在业务场景中结合搜索结果的内容，扩充信息内容源，丰富展现效果，提升用户的查询满意度。

## Why this project is used

联网搜索MCP(Model Context Protocol，MCP)基于腾讯云产品-联网搜索API（Web Search API，wsa）封装而成，底层搜索引擎来源于搜狗搜索，以互联网全网公开资源为基础，实现了从收录至召回排序全链路的智能搜索增强。合作伙伴通过检索词请求接口，以JSON形式返回搜索结果对应的排序信息、数据字段，可在业务场景中结合搜索结果的内容，扩充信息内容源，丰富展现效果，提升用户的查询满意度。

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/bahlo/generic-list-go, github.com/buger/jsonparser, github.com/bytedance/sonic, github.com/bytedance/sonic/loader, github.com/cloudwego/base64x, github.com/google/uuid, github.com/invopop/jsonschema, github.com/klauspost/cpuid/v2, github.com/mailru/easyjson, github.com/mark3labs/mcp-go, github.com/spf13/cast, github.com/tencentcloud/tencentcloud-sdk-go/tencentcloud/common, github.com/twitchyliquid64/golang-asm, github.com/wk8/go-ordered-map/v2, github.com/yosida95/uritemplate/v3, golang.org/x/arch, golang.org/x/sys, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, constants/constants.go, prosearch/api.go, prosearch/entity.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/WebSearchMCP/blob/main/README.md
- README SHA: 479358e69d652f614dc38d76b7c1238fc7d0c2e3
- Manifests: go.mod
- Sampled source files: main.go, constants/constants.go, prosearch/api.go, prosearch/entity.go
- Git tree state: captured
- Evidence fingerprint: d352ab65cab7e9bfc2e8106fd900c379e5505b0362b5b4e8efadef639968f5f9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
