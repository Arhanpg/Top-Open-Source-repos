# baidu/grafana-tsdb-datasource-backend

- Company: Baidu
- Account: baidu
- Repository: https://github.com/baidu/grafana-tsdb-datasource-backend
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:06:53+00:00

## Project purpose

为百度的TSDB数据源插件grafana-tsdb-datasource提供的后台代理程序。主要完成访问认证和请求代理转发的功能。 由于Grafana不支持百度云使用公钥和私钥（AK&SK）计算签名的鉴权方式，为保证用户AK和SK的安全，因此需要通过一个代理服务进行签名计算和请求转发。

## Why this project is used

为百度的TSDB数据源插件grafana-tsdb-datasource提供的后台代理程序。主要完成访问认证和请求代理转发的功能。 由于Grafana不支持百度云使用公钥和私钥（AK&SK）计算签名的鉴权方式，为保证用户AK和SK的安全，因此需要通过一个代理服务进行签名计算和请求转发。

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @baiducloud/sdk, config, debug, koa, koa-bodyparser, koa-convert, koa-json, koa-logger, koa-onerror, koa-router, koa2-cors, nodemon
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.js, routes/index.js, config/config.js, tsdbProxy.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/baidu/grafana-tsdb-datasource-backend/blob/master/README.md
- README SHA: 86a2f913f65c59da1178297040421c9f7ce79d7b
- Manifests: package.json
- Sampled source files: app.js, routes/index.js, config/config.js, tsdbProxy.js
- Git tree state: captured
- Evidence fingerprint: 5642ff7589a43fb2b523790c5f9847d392cd47f87182b1a13b6dbdef68d97afb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
