# Tasks

## 1. Upgrade

- [x] 1.1 Upgrade `github.com/labstack/echo/v5` to v5.5.0 (`go get`, `go mod tidy`)
- [x] 1.2 Pin `golang:1.27.5-alpine` and `golang:1.27.5-bookworm` by digest in `Dockerfile` and
  `docker/tools.Dockerfile`
- [x] 1.3 Upgrade the indirect `github.com/pion/dtls/v3` to v3.1.16 so govulncheck passes
- [x] 1.4 Check Echo's 5.5.0 behavior changes against `internal/httpserver` (TLS start, response unwrapping)

## 2. Validate

- [x] 2.1 Run `make check`, `make test`, `make test-db` and `make build`; `dist/meethub version` runs
