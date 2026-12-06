# aws/amazon-sagemaker-operator-for-k8s

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-sagemaker-operator-for-k8s
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:07:53+00:00

## Project purpose

Amazon SageMaker Operators for Kubernetes are operators that can be used to train machine learning models, optimize hyperparameters for a given model, run batch transform jobs over existing models, and set up inference endpoints. With these operators, users can manage their jobs in Amazon SageMaker from their Kubernetes cluster in Amazon Elastic Kubernetes Service EKS.

## Why this project is used

Amazon SageMaker operator for Kubernetes

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Python, Mustache
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Jeffail/gabs/v2, github.com/adammck/venv, github.com/aws/amazon-sagemaker-operator-for-k8s, github.com/aws/aws-sdk-go, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/gogo/protobuf, github.com/google/go-cmp, github.com/google/uuid, github.com/onsi/ginkgo, github.com/onsi/gomega, github.com/pkg/errors, github.com/prometheus/client_golang, github.com/spf13/cobra, github.com/spf13/pflag, go.uber.org/zap, golang.org/x/net, google.golang.org/appengine, k8s.io/api, k8s.io/apimachinery, k8s.io/cli-runtime, k8s.io/client-go, sigs.k8s.io/controller-runtime
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, smlogs-kubectl-plugin/cmd/kubectl-smlogs.go, smlogs-kubectl-plugin/pkg/cmd/cloudwatchlogs_client.go, smlogs-kubectl-plugin/pkg/cmd/smlogs.go

## Setup and usage

- Usage: > :note: The following steps do not install the latest version of SageMaker Operators for Kubernetes. Find the link to the new ACK-based SageMaker Operators for Kubernetes project in the warning message above.
- Usage: First, you must install the operators. After installation is complete, create a TrainingJob YAML specification by following one of the samples, like samples/xgboost-mnist-trainingjob.yaml. Then, use kubectl to create and monitor the progress of your job:
- Usage: $ kubectl apply -f xgboost-mnist-trainingjob.yaml
- Usage: trainingjob.sagemaker.aws.amazon.com/xgboost-mnist created
- Usage: $ kubectl get trainingjob
- Usage: NAME STATUS SECONDARY-STATUS CREATION-TIME SAGEMAKER-JOB-NAME
- Usage: xgboost-mnist InProgress Starting 2019-11-26T23:38:11Z xgboost-mnist-cf1e16fb10a511eaaa450a350733ba06
- Usage: Once the job starts training, you can use a kubectl plugin to stream training logs:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-sagemaker-operator-for-k8s/blob/master/README.md
- README SHA: 5217fb40c393b546424d8be83f5c30a708beb0be
- Manifests: go.mod, Makefile, smlogs-kubectl-plugin/go.mod, smlogs-kubectl-plugin/Makefile
- Sampled source files: main.go, smlogs-kubectl-plugin/cmd/kubectl-smlogs.go, smlogs-kubectl-plugin/pkg/cmd/cloudwatchlogs_client.go, smlogs-kubectl-plugin/pkg/cmd/smlogs.go
- Git tree state: captured
- Evidence fingerprint: 3e7f29246dc0b97a52a8ae3e9af694739e14adb5c6b68f9b2224e5b72fdaffad

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
