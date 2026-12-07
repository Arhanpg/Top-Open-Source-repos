# aws-samples/sample-agentcore-gateway-alternative-solution

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-gateway-alternative-solution](https://github.com/aws-samples/sample-agentcore-gateway-alternative-solution)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-gateway-alternative-solution/blob/main/README.md)
- README blob SHA: fc6dc30491a07c7f7fd0a404ccece1cf56168dc6
- README bytes captured: 10085
- README truncated at capture limit: False
- Repository ID: 1303537731
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:07:58+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- sample-agentcore-gateway-alternative-solution
- 一、部署
- 1) 网关本体。零参数即可: 自动准备镜像 + 无证书内网 HTTP 模式部署。
- 可选: CERT_ARN=... (启用 HTTPS,不传=内网HTTP)  INTERNET_FACING=true (公网,需ICP)
- DEPLOY_EMBEDDING=false (关语义搜索, 同时跳过 bge-m3 构建)
- SKIP_PUSH_IMAGES=true (镜像已在 ECR 时加速重部署)
- 2) 管理控制台 (可选)。想本地浏览器登录就加 DEPLOY_BASTION=true。
- 自动读网关栈输出; 预置管理员账号 (密码不设则生成并打印一次); 灌 SigV4 key 入网关。
- 3) e2e 测试栈 (可选, 最后部署)
- 自动读网关+控制台栈输出; 检测到控制台则启用 admin-console 测试 phase。
- 二、使用
- 用网关
- 用 Admin Console（本地浏览器登录）
- 前置: 本地装 AWS CLI + session-manager-plugin + 中国区凭证。
- 部署控制台时带了 DEPLOY_BASTION=true 才有跳板机 (没带就重跑一次那条命令)。
- 1) 起隧道 (直接复制 .agent-gateway.env 里的 CONSOLE_BASTION_TUNNEL_CMD, 或):
- 保持此终端开着。
- 2) 浏览器打开 http://localhost:8443 —— 就是控制台。
- 3) 用 CONSOLE_ADMIN_USERNAME (默认 admin) + 部署时设的密码登录。
- 跑 e2e 验证
- 三、其他信息
- 为什么是这套架构
- 组件
- 运行单元测试
- 本地开发
- Admin Console 本地开发 (BFF + 前端 dev server) 见 admin_console/README.md
- 文档
- 需求覆盖速查
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 250,284 |
| TypeScript | 91,591 |
| Shell | 33,703 |
| Dockerfile | 6,022 |
| JavaScript | 4,496 |
| HTML | 313 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- admin_console/Dockerfile (capture: captured)
- semantic_search/requirements.txt (capture: captured) — dependency clues: PyJWT, fastapi, httpx, opentelemetry-exporter-otlp, opentelemetry-instrumentation-fastapi, opentelemetry-sdk, psycopg, pydantic, uvicorn
- shim/Dockerfile (capture: captured)
- shim/requirements.txt (capture: captured) — dependency clues: PyJWT, boto3, botocore, fastapi, httpx, opentelemetry-exporter-otlp, opentelemetry-instrumentation-fastapi, opentelemetry-sdk, psycopg, pydantic, uvicorn
- admin_console/backend/requirements.txt (capture: captured) — dependency clues: PyJWT, bcrypt, boto3, botocore, fastapi, httpx, itsdangerous, pydantic, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-11T03:23:29Z
- Last pushed: 2026-09-11T02:44:42Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-gateway-alternative-solution)
- [README](https://github.com/aws-samples/sample-agentcore-gateway-alternative-solution/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-gateway-alternative-solution/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-gateway-alternative-solution/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
