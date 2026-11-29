# Tencent/TiMiHOKGameTranslator

- Company: Tencent
- GitHub account: [https://github.com/Tencent](https://github.com/Tencent)
- Mapping status: verified
- Repository: [Tencent/TiMiHOKGameTranslator](https://github.com/Tencent/TiMiHOKGameTranslator)
- Default branch: main
- README: [Open upstream README](https://github.com/Tencent/TiMiHOKGameTranslator/blob/main/README.md)
- README blob SHA: ad404f844ca2472e3fbaa388d3bc52ea2ac6518f
- README bytes captured: 9513
- README truncated at capture limit: False
- Repository ID: 1459768393
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-29T13:25:18+00:00

### Short excerpt (up to 300 words)

> No README excerpt captured. Use the upstream README link.

### README headings

- TiMi峡谷游译官TiMiHOKGameTranslator · 游戏本地化翻译与自动化测试开源工程
- 子仓库一览
- 整体架构
- 模块介绍
- 1. 翻译工具链 · `timi_hok_game_translator`
- 2. 评测集 · `GameTrans_EvalSet`
- 3. LQA 采集端
- 4. LQA 还原端
- 5. LQA 平台 · `LQA_WMP`
- 快速开始
- 1. 部署平台
- 2. 游戏工程接入采集插件（二选一）
- Unity：把 Unity_LQATool_Plugin 放到 Assets/ 下，开启后按 F9 Dump
- UE   ：把 Plugins/LQATool 复制到工程 Plugins/，运行时执行 r.EnableLQATool 1
- 3. 编辑器接入还原插件，配置平台 Host / JWT / 项目 ID / 任务 ID
- Unity：Tools/LQA/平台/配置/...
- 4. 用混元 MT3 翻译工具链生成 key→译文 表，在还原端「译文文件配置」中指定
- 5. 拉取任务 → 还原 → 提交；平台 AI 识别后审核、提单
- 典型工作流
- 主要作者
- 贡献
- 许可证
- 致谢

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

No selected README section excerpts were captured.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,570,837 |
| C++ | 941,112 |
| C# | 656,784 |
| JavaScript | 271,126 |
| Vue | 233,056 |
| TypeScript | 98,774 |
| CSS | 33,480 |
| SCSS | 16,161 |
| Dockerfile | 2,846 |
| C | 2,249 |
| Go Template | 2,043 |
| HTML | 1,328 |
| Shell | 869 |
| Smarty | 61 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- TiMi_HOK_Game_Translator/requirements.txt (capture: captured) — dependency clues: PyYAML, apscheduler, fastapi, lxml, openai, openpyxl, pandas, pytest, pytest-cov, python-dotenv, requests, ruamel.yaml, ruff, schedule, tqdm, uvicorn
- Unity_LQARestore_Plugin/package.json (capture: captured)
- Unity_LQATool_Plugin/package.json (capture: captured)
- LQA_WMP/lqa_service/Dockerfile (capture: captured)
- LQA_WMP/lqa_service/requirements.txt (capture: captured) — dependency clues: flask, gevent, gunicorn, numpy, opencv-python-headless, requests
- LQA_WMP/server/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 37
- Forks at capture: 3
- Last updated: 2026-11-27T09:15:25Z
- Last pushed: 2026-11-24T10:57:12Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Tencent/TiMiHOKGameTranslator)
- [README](https://github.com/Tencent/TiMiHOKGameTranslator/blob/main/README.md)
- [Issues](https://github.com/Tencent/TiMiHOKGameTranslator/issues)
- [Releases](https://github.com/Tencent/TiMiHOKGameTranslator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
