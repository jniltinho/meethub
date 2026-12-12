## MODIFIED Requirements

### Requirement: Containerized build
`make build` SHALL build the SPA and the Go binary inside Docker containers with pinned base images, needing only
Docker (and make) on the host, and SHALL write a single static `dist/meethub` executable for linux/amd64. The Go
images (the build stage and the tools image) SHALL pin the same Go release, by tag and digest.

#### Scenario: Build on a clean host
- **GIVEN** a host with Docker and make but no Go or Node.js
- **WHEN** the developer runs `make build`
- **THEN** `dist/meethub` exists, a check inside Docker confirms a static ELF x86-64 executable, and
  `dist/meethub version` prints the git version

#### Scenario: Build with Docker only
- **GIVEN** a fresh clone on a host with Docker and nothing else (no make, Go or Node.js)
- **WHEN** the developer runs the single `docker build --platform linux/amd64 --target export --output dist .` command
  documented in the README
- **THEN** `dist/meethub` is produced, reporting version `dev` when no version is passed

#### Scenario: One Go release for build and checks
- **GIVEN** the `GO_IMAGE` arguments of `Dockerfile` and `docker/tools.Dockerfile`
- **WHEN** they are compared
- **THEN** both name the same `golang:<version>` release, each followed by an `@sha256:` digest
