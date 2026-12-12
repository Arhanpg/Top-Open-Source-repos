# aws-samples/whisper-transcription-awsbatch-inferentia-blog

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/whisper-transcription-awsbatch-inferentia-blog](https://github.com/aws-samples/whisper-transcription-awsbatch-inferentia-blog)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/whisper-transcription-awsbatch-inferentia-blog/blob/main/README.md)
- README blob SHA: b9344a58e2ae6fa80b6074fda57d6aa7edadc75d
- README bytes captured: 18472
- README truncated at capture limit: False
- Repository ID: 830163175
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-12T02:16:20+00:00

### Short excerpt (up to 300 words)

> The solution architecture depicted aws s3 cp ./whisper_large-v3_1_neuron_encoder.pt See CONTRIBUTING for more

### README headings

- Whisper audio transcription powered by AWS Batch and AWS Inferentia
- Highlights of What’s New in Version v2.0.0
- Performance Improvements
- Additional Updates
- Deploy the solution
- Solution overview
- Implementing the solution
- Choose AMI
- Build the docker image
- Exit container after the job is done
- Ensure the model is cached during the image build rather than during runtime
- Stage script to create model artifacts
- For inference
- Push image to AWS ECR
- Export the model artifacts
- Step 1. Launch an inf2.8xlarge EC2 instance and SSH in.
- Step 2. Pull image from Amazon ECR.
- Step 3. Run container and attach to shell
- Step 4. Once attached to the container, run the export-model.py script.
- Step 5. Exit the container and copy the files to the host
- Obtain container ID
- Model artifacts retrieval
- Step 6. Once these files are copied to the host you can then upload them to the S3 location you've designated for your model artifacts.
- Create AWS Batch job queue -- You can skip the following steps if you already deployed the solution with the AWS CloudFormation template
- Step 1. Configure job and orchestration type
- Step 2. Create a compute environment
- Step 3. Create a job queue
- Step 4. Create a job definition
- Step 5. Submit job
- Step 6. Review and create

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution overview

> The solution architecture depicted

### Architecture and design: Step 6. Once these files are copied to the host you can then upload them to the S3 location you've designated for your model artifacts.

> aws s3 cp ./whisper_large-v3_1_neuron_encoder.pt

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 17,364 |
| Shell | 5,470 |
| Dockerfile | 856 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: datasets, librosa, soundfile, torchaudio, transformers

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 20
- Forks at capture: 4
- Last updated: 2026-08-05T17:59:23Z
- Last pushed: 2026-09-01T21:03:01Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/whisper-transcription-awsbatch-inferentia-blog)
- [README](https://github.com/aws-samples/whisper-transcription-awsbatch-inferentia-blog/blob/main/README.md)
- [Issues](https://github.com/aws-samples/whisper-transcription-awsbatch-inferentia-blog/issues)
- [Releases](https://github.com/aws-samples/whisper-transcription-awsbatch-inferentia-blog/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
