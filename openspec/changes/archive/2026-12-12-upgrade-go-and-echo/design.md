# Design

## Context

The HTTP layer (`internal/httpserver`) runs on Echo v5 through `echo.StartConfig.Start` with a `TLSConfig` built by
`internal/tlsutil` (certificates already set). Builds and checks run only in Docker, on images pinned by tag and
digest.

## Goals / Non-Goals

**Goals:** the newest Echo v5 and Go patch releases, with the build still reproducible.

**Non-Goals:** raising the `go` language directive; other dependency upgrades (except `pion/dtls/v3`, needed for govulncheck); adopting new Echo APIs (5.5.0 adds
none).

## Decisions

- **Pin by digest.** `golang:1.27.5-alpine@sha256:116c17d8…` and `golang:1.27.5-bookworm@sha256:d4287285…`, as the
  1.27.4 pins were, so a rebuilt tag cannot change the toolchain under us.
- **Keep `go 1.27`.** The directive is the minimum language version; a patch release changes nothing there, and
  adding a `toolchain` line would only matter outside Docker, where builds are not supported.
- **No code change.** Each Echo behavior change was checked against the code: TLS certificates are on our own
  `tls.Config` before `Start`, so the StartTLS clone does not matter; the error handler already uses
  `echo.UnwrapResponse`.

## Risks / Trade-offs

- A behavior change Echo did not list → caught by `make test` and `make test-db`, which exercise the API, the
  WebSocket and the SPA fallback through the real Echo instance.
