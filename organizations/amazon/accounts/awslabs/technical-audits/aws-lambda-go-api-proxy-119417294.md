# awslabs/aws-lambda-go-api-proxy

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-lambda-go-api-proxy
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:19:56+00:00

## Project purpose

aws-lambda-go-api-proxy makes it easy to run Go APIs written with frameworks such as Gin with AWS Lambda and Amazon API Gateway.

## Why this project is used

lambda-go-api-proxy makes it easy to port APIs written with Go frameworks such as Gin (https://gin-gonic.github.io/gin/ ) to AWS Lambda and Amazon API Gateway.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/BurntSushi/toml, github.com/CloudyKit/fastprinter, github.com/CloudyKit/jet/v6, github.com/Joker/jade, github.com/Shopify/goreferrer, github.com/andybalholm/brotli, github.com/aws/aws-lambda-go, github.com/awslabs/aws-lambda-go-api-proxy, github.com/aymerick/douceur, github.com/bytedance/sonic, github.com/chenzhuoyu/base64x, github.com/fatih/structs, github.com/flosch/pongo2/v4, github.com/fsnotify/fsnotify, github.com/gabriel-vasile/mimetype, github.com/gin-contrib/sse, github.com/gin-gonic/gin, github.com/go-chi/chi/v5, github.com/go-playground/locales, github.com/go-playground/universal-translator, github.com/go-playground/validator/v10, github.com/goccy/go-json, github.com/gofiber/fiber/v2, github.com/golang/snappy, github.com/gomarkdown/markdown, github.com/google/go-cmp, github.com/google/uuid, github.com/gorilla/css, github.com/gorilla/mux, github.com/iris-contrib/schema, github.com/josharian/intern, github.com/json-iterator/go, github.com/kataras/blocks, github.com/kataras/golog, github.com/kataras/iris/v12, github.com/kataras/pio, github.com/kataras/sitemap, github.com/kataras/tunnel, github.com/klauspost/compress, github.com/klauspost/cpuid/v2, github.com/kr/pretty, github.com/labstack/echo/v4, github.com/labstack/gommon, github.com/leodido/go-urn, github.com/mailgun/raymond/v2, github.com/mailru/easyjson, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/microcosm-cc/bluemonday, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/nxadm/tail, github.com/onsi/ginkgo, github.com/onsi/gomega, github.com/pelletier/go-toml/v2, github.com/rivo/uniseg, github.com/rogpeppe/go-internal, github.com/russross/blackfriday/v2, github.com/schollz/closestmatch, github.com/sirupsen/logrus, github.com/tdewolff/minify/v2, github.com/tdewolff/parse/v2, github.com/twitchyliquid64/golang-asm, github.com/ugorji/go/codec, github.com/urfave/negroni, github.com/valyala/bytebufferpool, github.com/valyala/fasthttp, github.com/valyala/fasttemplate, github.com/valyala/tcplisten, github.com/vmihailenco/msgpack/v5, github.com/vmihailenco/tagparser/v2, github.com/yosssi/ace, golang.org/x/arch, golang.org/x/crypto, golang.org/x/exp, golang.org/x/net, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/protobuf, gopkg.in/ini.v1, gopkg.in/tomb.v1, gopkg.in/yaml.v2, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: sample/main.go, core/core_suite_test.go, core/request.go, core/request_test.go

## Setup and usage

- Getting started: Install required dependencies.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-lambda-go-api-proxy/blob/master/README.md
- README SHA: 207351bb1f2a357222ecb93dc745610238669c1a
- Manifests: go.mod, Makefile, sample/go.mod
- Sampled source files: sample/main.go, core/core_suite_test.go, core/request.go, core/request_test.go
- Git tree state: captured
- Evidence fingerprint: 6cb4c42d28b5aba32ec582115b8f8ace35170f70550982f0d209aa6de95fdde8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
