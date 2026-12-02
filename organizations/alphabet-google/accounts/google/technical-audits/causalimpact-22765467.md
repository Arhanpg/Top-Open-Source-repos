# google/CausalImpact

- Company: Alphabet (Google)
- GitHub account: [google](https://github.com/google)
- Repository: https://github.com/google/CausalImpact
- Default branch inspected: master
- Repository ID: 22765467
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README and primary package/build manifest inspected; existing sampled source-file references were not exhaustively traced; no build, test, runtime or deployment execution.
- Confidence: high for README-described project capabilities; medium for stack interpretation.

## Project purpose

CausalImpact is an R package for estimating the causal effect of a designed intervention on a time series using Bayesian structural time-series models.

## Why this project is used

Analysts use it to estimate how a response series might have evolved after an intervention if the intervention had not occurred, particularly when a randomized experiment is unavailable.

## Core features

- **Bayesian structural time-series model:** Uses a Bayesian structural time-series model to estimate the counterfactual response path after an intervention.
- **Non-experimental intervention analysis:** Targets settings such as evaluating the incremental effect of a marketing campaign when a randomized experiment is not available.
- **Control time-series approach:** The documented method assumes the outcome can be explained using control series that were not affected by the intervention.
- **Post-intervention causal effect estimate:** The package compares the observed response after intervention with the estimated no-intervention counterfactual to estimate impact.
- **R package installation and documentation:** Published as an installable R package with online reference documentation, examples and a statistical-method paper.

## Technology stack

- Languages: R
- Frameworks/libraries: Bayesian structural time-series modeling; bsts
- Dependencies: assertthat >=0.2.0, Boom, ggplot2, zoo, bsts >=0.9.0
- Build/package tools: R package DESCRIPTION metadata, R package installation tooling
- Runtimes: R >=4.5.0 (DESCRIPTION requirement)
- Databases/storage: Not established / not applicable
- Infrastructure: Not established
- Platforms: R environment

## Setup and usage

- Install from CRAN with `install.packages("CausalImpact")` and load it using `library(CausalImpact)`.
- Read the package documentation and validate that candidate control time series are not affected by the intervention.
- The README and DESCRIPTION manifest were inspected; package installation and statistical analysis were not run.

## Limitations and caveats

- Causal conclusions from non-experimental data require strong assumptions; the README specifically requires control series unaffected by the intervention and a stable relationship during the post-intervention period.
- The method does not make an observational study equivalent to a randomized experiment; model specification and control selection require domain judgment.
- The package is an R implementation; the README recommends the separate TFP CausalImpact repository for Python users.
- No R package install, model fit, diagnostic check or result reproduction was performed.

## Evidence and provenance

- Upstream README: https://github.com/google/CausalImpact/blob/master/README.md
- README blob SHA recorded in catalogue evidence: `7bbdb483bc78a9163de1279e9b3b67cd556ae3e2`
- Primary manifest inspected: [DESCRIPTION](https://github.com/google/CausalImpact/blob/master/DESCRIPTION)
- Company/account association: verified in `config/company_accounts.csv`.
- This manual review covers maintainer documentation and primary manifest evidence. It is not an exhaustive source-code, build, test, security, deployment or performance audit.
