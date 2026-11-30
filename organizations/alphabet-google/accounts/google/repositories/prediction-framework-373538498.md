# google/prediction_framework

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/prediction_framework](https://github.com/google/prediction_framework)
- Default branch: main
- README: [Open upstream README](https://github.com/google/prediction_framework/blob/main/README.md)
- README blob SHA: fd6aa6720a5e5837e5cd66f60469d7f714478250
- README bytes captured: 34167
- README truncated at capture limit: False
- Repository ID: 373538498
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T15:11:00+00:00

### Short excerpt (up to 300 words)

> This solutions simplifies deployment This table stores all demo_pltv_example_prepare_periodic_tx_tracking demo_pltv_example_long_running_tasks demo_pltv_example_prediction_tracking demo_pltv_example_unitary_prediction_tracking_test-ltv-deploy.ltv_ml.predictions_20200511 The framework will fit

### README headings

- Prediction framework
- Summary
- Prerequisites
- What is this framework?
- What does this framework do?
- Understanding the different steps
- Understanding the BQ tables
- `all_periodic_transactions_YYYYMMDD`
- `prepared_periodic_transactions_YYYYMMDD`
- `prepared_new_customers_periodic_transactions_YYYYMMDD`
- `predictions_YYYYMMDD`
- `metadata`
- `training_data_features_YYYYMMDD`
- Additional custom tables
- Why this table choice?
- Understanding the Firestore collections
- `<DEPLOYMENT_NAME>.<SOLUTION_PREFIX>_prepare_periodic_tx_tracking`
- `<DEPLOYMENT_NAME>.<SOLUTION_PREFIX>_prediction_tracking`
- `<DEPLOYMENT_NAME>.<SOLUTION_PREFIX>_long_running_tasks`
- `<DEPLOYMENT_NAME>.<SOLUTION_PREFIX>_unitary_prediction_tracking<prediction_table>`
- Collection names examples:
- What can I do with the predictions?
- How to instantiate the framework for your use case
- Directory structure
- Training phase
- Prediction phase
- Environment Variables Setting
- BQ Data source settings
- Tuning parameters
- Polling & throttling settings

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Summary

> This solutions simplifies deployment

### Features and capabilities: `training_data_features_YYYYMMDD`

> This table stores all

### Getting started and usage: Collection names examples:

> demo_pltv_example_prepare_periodic_tx_tracking demo_pltv_example_long_running_tasks demo_pltv_example_prediction_tracking demo_pltv_example_unitary_prediction_tracking_test-ltv-deploy.ltv_ml.predictions_20200511

### Technology and requirements: Prerequisites

> The framework will fit

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 100,816 |
| Shell | 48,947 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cfs/data_source_transactions_extractor/requirements.txt (capture: captured) — dependency clues: functions-framework, google-cloud-bigquery, google-cloud-bigquery_datatransfer, google-cloud-logging, google-cloud-pubsub, pandas, pyarrow
- cfs/filter_transactions/requirements.txt (capture: captured) — dependency clues: functions-framework, google-cloud-bigquery, google-cloud-bigquery-storage, google-cloud-firestore, google-cloud-functions, google-cloud-pubsub, pandas, pyarrow
- cfs/long_running_task_poller/requirements.txt (capture: captured) — dependency clues: functions-framework, google-auth, google-cloud-automl, google-cloud-bigquery, google-cloud-firestore, google-cloud-logging, google-cloud-pubsub, protobuf, requests
- cfs/long_running_task_writer/requirements.txt (capture: captured) — dependency clues: functions-framework, google-cloud-bigquery, google-cloud-firestore, google-cloud-logging, google-cloud-pubsub
- cfs/post_process_batch_predictions/requirements.txt (capture: captured) — dependency clues: functions-framework, google-cloud-bigquery, google-cloud-bigquery_datatransfer, google-cloud-logging, google-cloud-pubsub
- cfs/predict_transactions_batch/requirements.txt (capture: captured) — dependency clues: functions-framework, google-auth, google-cloud-bigquery, google-cloud-bigquery-storage, google-cloud-firestore, google-cloud-logging, google-cloud-pubsub, google.cloud.logging, pandas, pyarrow, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 42
- Forks at capture: 6
- Last updated: 2026-07-21T09:18:18Z
- Last pushed: 2021-07-29T10:37:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/prediction_framework)
- [README](https://github.com/google/prediction_framework/blob/main/README.md)
- [Issues](https://github.com/google/prediction_framework/issues)
- [Releases](https://github.com/google/prediction_framework/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
