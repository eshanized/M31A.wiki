# Development Guide

## Building M31 Autonomous

## Prerequisites

- Go 1.25+
- Git
- golangci-lint (for linting)
- goreleaser (for releases, optional)

## Building

```bash
# Clone the repository
git clone https://github.com/eshanized/M31A.git
cd M31A

# Build optimized binary
make build

# Build debug binary (with symbols)
make debug

# Build and run immediately
make dev

# Install to $GOBIN
make install
```

All builds use `CGO_ENABLED=0` for static binaries. Version info is injected via ldflags:

```go
var (
    Version = "dev"     // git describe --tags
    Commit  = "..."     // git rev-parse --short HEAD
    Date    = "..."     // date -u
)
```

## Testing

```bash
# Run all tests with race detector and coverage
make test

# Run tests without race detector (faster)
make test-fast

# Run tests with verbose output
make test-verbose

# Run a specific test
make test-specific TEST=TestReplModel

# Run benchmarks
make bench

# Generate HTML coverage report
make cover
```

### Coverage Targets

| Package | Target |
|---------|--------|
| Overall | 75% |
| `internal/engine/taskrunner` | 90% |
| `internal/engine/bisect` | 90% |
| `internal/engine/rollback` | 90% |

### Test Organization

Tests follow Go conventions with `_test.go` files alongside source files. Additional test patterns:

- `*_extra_test.go` -- Extended test coverage beyond the primary test file
- `*_security_test.go` -- Security-specific tests (SSRF, permissions, path traversal)
- `*_integration_test.go` -- Cross-package integration tests
- `test_helpers_test.go` -- Shared test utilities

## Code Quality

```bash
# Run golangci-lint
make lint

# Run linter with auto-fix
make lint-fix

# Run go vet
make vet

# Format all Go files
make fmt

# Clean up go.mod
make tidy

# Run all checks (fmt + tidy + vet + test)
make check
```

### Linter Configuration

**Source:** [`.golangci.yml`](https://github.com/eshanized/M31A/blob/master/.golangci.yml)

The project uses golangci-lint with a 5-minute timeout. Linting is run in CI on every push.

## Cross-Compilation

```bash
# Build for all supported platforms
make cross

# Build for a specific platform
make build-linux-amd64
make build-darwin-arm64
make build-windows-amd64
```

Supported platforms:
- Linux (amd64, arm64)
- macOS (amd64, arm64)
- Windows (amd64, arm64)

## Releases

Releases use [GoReleaser](https://goreleaser.com/):

```bash
# Snapshot release (local testing)
make release

# Dry run
make release-dry
```

**Source:** [`.goreleaser.yaml`](https://github.com/eshanized/M31A/blob/master/.goreleaser.yaml)

## CI/CD

**Source:** [`.github/workflows/ci.yml`](https://github.com/eshanized/M31A/blob/master/.github/workflows/ci.yml)

CI runs on every push and pull request:
1. Go setup with module caching
2. `go vet ./...`
3. `golangci-lint run`
4. `go test -race -cover ./...`

### Dependabot

**Source:** [`.github/dependabot.yml`](https://github.com/eshanized/M31A/blob/master/.github/dependabot.yml)

Automated dependency updates for Go modules and GitHub Actions.

## Project Structure Conventions

### Package Naming

- `internal/` packages are private (not importable by external projects)
- `internal/integrations/` and `internal/engine/` packages are public and importable (legacy `pkg/` removed in v1.7.1)
- Each public package has a `doc.go` with package-level documentation

### File Naming

- `*_unix.go` / `*_windows.go` -- Platform-specific code using build tags
- `*_test.go` -- Standard Go tests
- `*_extra_test.go` -- Additional test coverage

### Import Organization

```go
import (
    // Standard library
    "context"
    "fmt"

    // Third-party
    "github.com/charmbracelet/bubbletea"

    // Internal packages
    "github.com/eshanized/M31A/internal/config"
    "github.com/eshanized/M31A/internal/types"
    "github.com/eshanized/M31A/internal/integrations/keychain"
    "github.com/eshanized/M31A/internal/engine/session"
)
```

### Error Handling Patterns

- Use sentinel errors from `internal/errors/` for known failure modes
- Wrap errors with context: `fmt.Errorf("save checkpoint: %w", err)`
- Use `UserMessage()` for user-facing error display
- Return `toolResultError` for soft tool errors, regular errors for hard failures

### Concurrency Patterns

- Bubble Tea's single-threaded `Update()` loop for TUI state
- `sync.RWMutex` for provider registry and dispatcher
- `sync.Once` for lazy initialization (codeintel, tool definitions)
- `atomic.Bool` / `atomic.Int64` for lock-free counters and guards
- Channel-based communication between workflow engine and TUI

## Contributing

See [`CONTRIBUTING.md`](https://github.com/eshanized/M31A/blob/master/CONTRIBUTING.md) for:
- Code style guidelines
- Architecture rules
- PR conventions
- Issue templates

### Acceptance Tests

**Source:** [`scripts/verify_v1.sh`](https://github.com/eshanized/M31A/blob/master/scripts/verify_v1.sh)

The acceptance test suite validates the full V1 feature set:
- Build verification
- Tool execution
- Session persistence
- Provider fallback
- Workflow phases

## Utilities

```bash
# Show binary size
make size

# Show version info
make version

# Update dependencies
make deps

# Verify dependency checksums
make deps-verify

# Remove build artifacts
make clean

# Clean everything (including module cache)
make nuke
```
