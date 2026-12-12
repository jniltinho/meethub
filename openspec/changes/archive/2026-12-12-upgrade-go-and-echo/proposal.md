# Proposal

## Why

Echo v5.5.0 (2026-12-11) fixes a stack overflow on `Flush` from a `Response.Before` callback, query caching after
`SetRequest`, case-insensitive media types in `BindBody`, pooled contexts keeping old path strings and more.
Go 1.27.5 is the newest patch release of the toolchain; the build images still pin 1.27.4. And `make check` now
fails: govulncheck reports six reachable vulnerabilities (GO-2026-7040, -7056, -7057, -7066, -7068, -7069) in
`github.com/pion/dtls/v3` v3.1.10, pulled in by the LiveKit SDK and used by recordings and the TURN check.

## What Changes

- `github.com/labstack/echo/v5` goes from v5.4.5 to **v5.5.0** (`go.mod`, `go.sum`).
- The Go build images go from `golang:1.27.4` to **`golang:1.27.5`** (alpine in `Dockerfile`, bookworm in
  `docker/tools.Dockerfile`), still pinned by digest.
- `github.com/pion/dtls/v3` (indirect) goes from v3.1.10 to **v3.1.16**, which fixes all six.
- The `go 1.27` directive in `go.mod` stays: the language version does not change.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `build-and-deploy`: the containerized build names the Go toolchain release its images pin.

## Impact

- `go.mod`, `go.sum`, `Dockerfile`, `docker/tools.Dockerfile`. No API, no migration, no configuration.
- Echo's listed behavior changes (StartTLS no longer mutating the caller's `TLSConfig`, JSONP, Stream, CSRF
  `ErrorHandler`, embedded pointer binding, `Router.Remove`) do not touch MeetHub: the server passes a complete
  `TLSConfig` to `StartConfig.Start`, and uses none of JSONP, `Stream`, Echo's CSRF middleware or `Router.Remove`.
