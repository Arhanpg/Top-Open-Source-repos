# baidu/baiducloud-sdk-go

- Company: Baidu
- GitHub account: [baidu](https://github.com/baidu)
- Repository: https://github.com/baidu/baiducloud-sdk-go
- Default branch inspected: master
- Repository ID: 156812558
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, available dependency/build metadata and selected implementation files inspected; no build, unit tests, runtime integration, cloud API call, deployment or performance/security test executed.
- Confidence: high for documented project purpose and features; medium for stack/runtime interpretation.

## Project purpose

BaiduCloud SDK for Go is the official Go-language client library for accessing Baidu Cloud services, including BCC compute, BLB load balancing, BOS object storage, CDS cloud disks, EIP elastic IP and VPC networking.

## Why this project is used

Go applications use the SDK's typed service clients and shared BCE request/credential layer to authenticate with Baidu Cloud APIs and manage cloud resources by region.

## Core features

- **Shared BCE client and configuration:** The `bce` package provides common credentials, configuration, HTTP request and response structures, endpoint resolution and API request support.
- **Access-key credential loading:** The README example loads credentials from an AK/SK JSON file and passes them into a region/timeout/checksum configuration.
- **Service-specific clients:** The repository includes service packages for BCC, BLB, BOS, CDS, EIP, VPC and billing, each exposing typed clients.
- **Region-aware endpoint resolution:** Service client code maps Baidu Cloud regions to service hostnames and builds API request URLs from region and path parameters.
- **Signed HTTP request preparation:** The BCE request layer canonicalizes HTTP method, URI, query and headers and prepares request headers for authenticated API requests.
- **Elastic IP example:** The README demonstrates creating an EIP client and listing EIPs in a selected region.
- **Unit-test files in service packages:** The repository includes Go test files for core BCE functions and several service operations.

## Technology stack

- Languages: Go
- Frameworks/libraries: Baidu Cloud BCE request/credential layer
- Dependencies: Go standard library packages (net/http, encoding/json, crypto/request-related standard packages), No third-party module manifest identified; module dependency resolution is not defined in the inspected repository tree
- Build/package tools: `go get` installation path in README; No go.mod found in inspected repository tree
- Runtimes: Go 1.8 or later as stated by the README
- Databases/storage: Not established / not applicable
- Infrastructure: Baidu Cloud service APIs: BCC, BLB, BOS, CDS, EIP and VPC
- Platforms: Go applications; service endpoint selection is region-aware

## Setup and usage

- The README requires Go 1.8 or later and documents installation with `go get -u github.com/baidu/baiducloud-sdk-go/...`.
- Create an AK/SK credentials JSON file, load it with `bce.NewCredentialsFromFile`, configure timeout/checksum/region and instantiate a service client such as `eip.NewEIPClient`.
- The repository tree contains service-specific `_test.go` files, but no Go module file was found in the inspected tree; dependency reproducibility and modern Go module setup require additional validation.
- No cloud API call, credentials use, build or Go test was performed.

## Limitations and caveats

- The README explicitly warns that the SDK is still under development and may change frequently.
- The Go 1.8 minimum and GOPATH-era `go get` instruction are historical; compatibility with current Go module workflows was not verified.
- Using the SDK requires valid Baidu Cloud access credentials, service permissions and supported regional endpoints.
- No API call, cloud resource creation, integration test or credential handling test was performed.

## Evidence and provenance

- Upstream README: https://github.com/baidu/baiducloud-sdk-go/blob/master/README.md
- README blob SHA recorded by the catalogue: `5a933c6aa0e41db698ff7d8ec5ac400a9f9dce27`
- Manifest/build evidence: No go.mod or conventional Go dependency manifest found in the inspected tree
- Selected implementation files inspected: bce/core.go, bce/request.go, bcc/client.go, eip/client.go, eip/eip.go, example/main/example.go
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual documentation/manifest and selected-source review. It is not an exhaustive source-code, build, test, deployment, security or performance audit.
