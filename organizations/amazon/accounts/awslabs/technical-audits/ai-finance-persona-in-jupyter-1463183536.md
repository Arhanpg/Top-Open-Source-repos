# awslabs/ai-finance-persona-in-jupyter

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/ai-finance-persona-in-jupyter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:18:47+00:00

## Project purpose

> **Disclaimer.** FinTyche is sample code provided for educational and illustrative > purposes only. It is not for use in production, and it is not financial, > investment, tax, or legal advice. Prices, portfolios, and other outputs are > produced by language-model-generated code and have not been checked for > financial correctness, so verify every result independently before relying on > it. Market data comes from Yahoo Finance through yfinance and is subject to > Yahoo's terms. You are responsible for your own use of this software, the > models you connect to it, and any decisions you make with its output.

## Why this project is used

> **Disclaimer.** FinTyche is sample code provided for educational and illustrative > purposes only. It is not for use in production, and it is not financial, > investment, tax, or legal advice. Prices, portfolios, and other outputs are > produced by language-model-generated code and have not been checked for > financial correctness, so verify every result independently before relying on > it. Market data comes from Yahoo Finance through yfinance and is subject to > Yahoo's terms. You are responsible for your own use of this software, the > models you connect to it, and any decisions you make with its output.

## Core features

- **Function discovery** — /quantlib-list [filter] / /pyportpf-list [filter]: **Function discovery** — /quantlib-list [filter] / /pyportpf-list [filter]
  - Evidence: README.md#Features
- **Inline documentation** — /quantlib-doc /: **Inline documentation** — /quantlib-doc /
  - Evidence: README.md#Features
- **Word-problem execution** — /quantlib-run /: **Word-problem execution** — /quantlib-run /
  - Evidence: README.md#Features
- **Notebook generation** — …-notebook [as ]: **Notebook generation** — …-notebook [as ]
  - Evidence: README.md#Features
- **You choose who runs the code** — when FinTyche resolves a word problem to a: **You choose who runs the code** — when FinTyche resolves a word problem to a
  - Evidence: README.md#Features
- **Conversational runs** — once a symbol is on the table you can just say: **Conversational runs** — once a symbol is on the table you can just say
  - Evidence: README.md#Features
- **Slash commands** — /quantlib-list, /quantlib-doc, /quantlib-run,: **Slash commands** — /quantlib-list, /quantlib-doc, /quantlib-run,
  - Evidence: README.md#Features
- **Per-chat model picker** — pick which LLM answers FinTyche's free-form quant-finance: **Per-chat model picker** — pick which LLM answers FinTyche's free-form quant-finance
  - Evidence: README.md#Features
- **Quant analytics helpers** — skills/quant_skills.py ships RiskAnalytics (Sharpe, max: **Quant analytics helpers** — skills/quant_skills.py ships RiskAnalytics (Sharpe, max
  - Evidence: README.md#Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: PyPortfolioOpt, QuantLib, jupyter_ai_persona_manager, jupyterlab-chat, litellm, nbformat, numpy, pandas, yfinance
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: jupyter_ai_fintyche/cli.py, jupyter_ai_fintyche/__init__.py, jupyter_ai_fintyche/backends.py, jupyter_ai_fintyche/core.py

## Setup and usage

- Usage: Mention @FinTyche in the Jupyter AI chat panel:
- Usage: @FinTyche doc how do I price a European call option
- Usage: @FinTyche run Date the fifteenth of June 2025
- Usage: @FinTyche notebook VanillaOption price a European call, spot 100, strike 100, r 0.05, vol 0.20, maturing 25 Aug 2027 as call_demo
- Usage: PyPortfolioOpt is driven the same way, through its /pyportpf-* commands (bare
- Usage: pyportpf-list, pyportpf-doc, … spellings work too):
- Usage: @FinTyche /pyportpf-list frontier
- Usage: @FinTyche /pyportpf-doc how do I build a minimum-volatility portfolio

## Limitations and caveats

- Security note: run and notebook run Python that a language model writes from your chat text. The
- Security note: code runs in your Jupyter server process, or in the fintyche process, with your user's
- Security note: permissions. It runs with a reduced set of builtins (no import, open, exec, or eval),
- Security note: but **this is not a security sandbox**. Python attribute access, and the modules bound into
- Security note: the namespace, can still reach the file system, network, and processes. QuantLib snippets run
- Security note: with ql/QuantLib, np, pd, and yf pre-bound; PyPortfolioOpt snippets run with
- Security note: pypfopt, np, pd, and yf pre-bound.
- Security note: Because the model's output depends on its input, text from an untrusted source (a pasted

## Evidence and provenance

- README: https://github.com/awslabs/ai-finance-persona-in-jupyter/blob/main/README.md
- README SHA: 867bcea9544c85f340fe57a751cbf6003c4a64f5
- Manifests: pyproject.toml
- Sampled source files: jupyter_ai_fintyche/cli.py, jupyter_ai_fintyche/__init__.py, jupyter_ai_fintyche/backends.py, jupyter_ai_fintyche/core.py
- Git tree state: captured
- Evidence fingerprint: b50738f0f8638b5da48d0f58efdc804920d701a64d3a26353b0a1f7a309ad519

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
