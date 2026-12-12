# AGENTS.md

**Cora** (**CO**ncatenate and **R**ead **A**ll) is a Go CLI tool that recursively walks a directory and concatenates matching files into a single output file using glob include/exclude patterns, custom separators, and path prefixes.

## Directory Layout

- `cora.go` — CLI entrypoint (`spf13/cobra`) and flag wiring
- `cora_test.go` — unit tests for CLI and concatenation behavior
- `pkg/concatenator/concatenator.go` — core directory traversal and file concatenation logic
- `.github/workflows/ci.yaml` — test workflow on `master` pushes and pull requests
- `.github/workflows/release.yaml` — cross-platform release binary builds, SHA256 checksums, and build provenance attestations

## Toolchain & Setup

- Go `1.26.x` (see `go.mod`).
- Download module dependencies:
  ```bash
  go mod download
  ```

## Build, Test & Lint Commands

These match `.github/workflows/ci.yaml`:

```bash
# Run tests
go test -v ./...

# Static analysis
go vet ./...

# Check formatting
gofmt -l .

# Build binary
go build -o cora .
```

## Git Hooks

Git hooks are configured in `.pre-commit-config.yaml`:
- **Commit stage (`pre-commit`)**: repo hygiene checks, `.env` guard, `gofmt` check, and `actionlint`.
- **Push stage (`pre-push`)**: `go vet ./...` and `go test ./...`.

Install locally with:

```bash
pre-commit install --install-hooks
```

Keep `.pre-commit-config.yaml` in sync with `.github/workflows/ci.yaml` when CI checks change.

## Conventions & Gotchas

- The default branch is `master`.
- GitHub Actions in `.github/workflows/` are pinned to full 40-character commit SHAs with version comments. Keep all new or updated actions SHA-pinned.
- Releases are triggered when a GitHub Release is created; `release.yaml` builds Linux, macOS, and Windows amd64 binaries, compresses them with UPX, generates `checksums.txt`, attests build provenance, and uploads the assets.
