# Architecture

## Overview

M31 Autonomous (M31A) is a modular AI agent framework built in Go with a Bubble Tea TUI. It routes user prompts through a seven-phase workflow engine, selects models by cost and quality, streams responses, and maintains full session history with cross-session learning and decision transparency.

The application is a single static binary compiled with `CGO_ENABLED=0`, ensuring maximum portability across platforms.

## Directory Layout

```
.
├── cmd/m31a/              # Binary entry point
│   ├── main.go            # CLI flag parsing, dependency wiring, TUI launch
│   └── usage.go           # Usage/help text generation
├── docs/                  # User-facing documentation
├── internal/              # Private packages (not importable)
│   ├── codeintel/         # Code intelligence: project indexing, relevance scoring
│   ├── config/            # TOML config loader, validation, project context detection
│   ├── context/           # Dynamic context registry (environment, git, instructions)
│   ├── decision/          # Decision logging: receipts, logger, query, redact
│   ├── errors/            # Sentinel errors for the entire application
│   ├── fileutil/          # Atomic file write utilities
│   ├── git/               # Git operations abstraction (commit, diff, log, stash)
│   ├── log/               # Structured logging infrastructure (slog-based)
│   ├── provider/          # LLM provider abstraction layer
│   │   ├── openrouter/    # OpenRouter API client (300+ models)
│   │   ├── zen/           # Zen API client (OpenCode gateway)
│   │   └── nvidia/        # NVIDIA NIM API client
│   ├── shell/             # Platform-aware shell command execution (Unix/Windows)
│   ├── tokens/            # tiktoken-based token counting and estimation
│   ├── tools/             # Tool registry, dispatcher, and all 19 built-in tools
│   │   └── subagent/      # Parallel subagent manager with profiles + worktree isolation
│   ├── tui/               # Bubble Tea TUI — 33 screens, 11 themes
│   │   ├── a11y/          # Accessibility: screen reader announcements, terminal detection
│   │   ├── commands/      # Slash command registry and built-in commands
│   │   ├── components/    # 40+ reusable TUI components
│   │   ├── layout/        # Flexbox-inspired layout system with responsive breakpoints
│   │   ├── streaming/     # LLM streaming pipeline with goroutine ownership model
│   │   ├── theme/         # Lipgloss theming + design tokens (dark/light/auto/custom)
│   │   └── tuitypes/      # TUI-specific type definitions
│   ├── types/             # Core type definitions shared across all packages
│   └── workflow/          # Seven-phase orchestration engine + runtime verification
│       └── prompts/       # Embedded markdown prompt templates
├── pkg/                   # Public, importable packages
│   ├── arbitrage/         # Model scoring, cost estimation, recommendation
│   ├── autodream/         # Context consolidation (AutoDream compressor)
│   ├── bisect/            # Git bisect wrapper for finding offending commits
│   ├── compaction/        # Session compaction with LLM-based summarization
│   ├── coordinator/       # Concurrent session coordinator with file locking
│   ├── history/           # Session history store (frecent ranking)
│   ├── keychain/          # OS keychain abstraction (Linux/macOS/Windows)
│   ├── ledger/            # Cross-session learning ledger (markdown-backed)
│   ├── metrics/           # Session observability pipeline (tool/LLM/phase metrics)
│   ├── retry/             # Exponential backoff retry policy with error classification
│   ├── rollback/          # Commit-chain manager (soft/hard/safe reset)
│   ├── session/           # Session lifecycle, persistence, checkpointing
│   ├── skills/            # Skill discovery: YAML-frontmatter slash commands
│   └── taskrunner/        # Sequential and parallel task executor
├── EFIE/                  # EFIE algorithm docs and patent white paper
├── scripts/               # Acceptance test suite (verify_v1.sh)
├── install.sh             # One-liner installer script
├── Makefile               # Build, test, lint, cross-compile, release targets
└── .goreleaser.yaml       # Cross-compile and release configuration
```

## Dependency Graph

```mermaid
graph TD
    Main[cmd/m31a/main.go] --> Config[internal/config]
    Main --> Log[internal/log]
    Main --> Keychain[pkg/keychain]
    Main --> Provider[internal/provider]
    Main --> Session[pkg/session]
    Main --> Tools[internal/tools]
    Main --> Git[internal/git]
    Main --> Ledger[pkg/ledger]
    Main --> Rollback[pkg/rollback]
    Main --> Autodream[pkg/autodream]
    Main --> Metrics[pkg/metrics]
    Main --> Compaction[pkg/compaction]
    Main --> Coordinator[pkg/coordinator]
    Main --> TUI[internal/tui]

    Tools --> Subagent[internal/tools/subagent]
    Tools --> Shell[internal/shell]
    TUI --> Commands[internal/tui/commands]
    TUI --> Components[internal/tui/components]
    TUI --> Theme[internal/tui/theme]
    TUI --> Streaming[internal/tui/streaming]
    TUI --> Layout[internal/tui/layout]
    TUI --> A11y[internal/tui/a11y]
    TUI --> Workflow[internal/workflow]

    Provider --> OR[provider/openrouter]
    Provider --> Zen[provider/zen]
    Provider --> NV[provider/nvidia]
    Provider --> Retry[pkg/retry]

    Workflow --> CodeIntel[internal/codeintel]
    Workflow --> Tokens[internal/tokens]
    Workflow --> Context[internal/context]
    Workflow --> Decision[internal/decision]
    Workflow --> Knowledge[workflow/knowledge]
    Workflow --> Shell2[internal/shell]

    style Main fill:#e1f5fe
    style TUI fill:#fff3e0
    style Workflow fill:#e8f5e9
    style Provider fill:#fce4ec
```

## Core Types

Defined in [`internal/types/types.go`](https://github.com/eshanized/M31A/blob/master/internal/types/types.go):

| Type | Purpose |
|------|---------|
| `WorkflowPhase` | Enum: idle, initialize, discuss, plan, execute, verify, ship, runtime |
| `TaskStatus` | Enum: pending, running, done, failed, skipped, unrecoverable |
| `RiskLevel` | Enum: safe, medium, dangerous, destructive |
| `ModelInfo` | Model metadata: ID, provider, pricing, context length, capabilities |
| `Message` | Chat message with role, content, segments, tool calls, usage |
| `ToolCall` | Structured tool invocation: ID, name, JSON input |
| `ToolResult` | Tool execution outcome: output, error, duration, truncation flag |
| `Tool` | Interface: Name, Description, RiskLevel, Execute |
| `SchemaProvider` | Optional interface for tools providing JSON Schema parameters |
| `Task` | Workflow task with ID, description, files, dependencies, acceptance criteria |
| `StreamChunk` | SSE stream delta: text, thinking duration, tool call fragments |
| `StreamIterator` | Cursor over streaming response with Next/Close functions |
| `DiffSummary` | Git diff statistics: additions, deletions, file status map |
| `HealReport` | Self-healing report: task ID, attempt, success, error type, strategy |
| `DecisionReceipt` | Decision log entry: timestamp, text, rationale, alternatives, cost, category |

## Constants

Defined in [`internal/types/constants.go`](https://github.com/eshanized/M31A/blob/master/internal/types/constants.go):

| Constant | Value | Purpose |
|----------|-------|---------|
| `MaxFileSize` | 5 MB | Maximum file read size |
| `MaxToolOutputChars` | 10,000 | Maximum tool output characters |
| `MaxHealAttempts` | 2 | Self-healing retry limit per task |
| `MaxPlanRetries` | 3 | Plan generation retry limit |
| `MaxPlanRefinements` | 5 | Plan refinement limit |
| `DefaultContextLength` | 128,000 | Fallback context window size |
| `MaxLLMResponseBytes` | 1 MB | Maximum LLM response size |
| `MaxSessionFileSize` | 50 MB | Maximum session file size (OOM protection) |
| `DefaultPermissionTimeout` | 300s | Permission modal timeout |
| `MaxToolsPerCall` | 16 | Maximum tool calls per LLM response |
| `DefaultMaxParallelTasks` | 4 | Maximum concurrent task execution |
| `DefaultMaxRecentModels` | 10 | Maximum recent models to remember |
| `DefaultSessionCacheTTL` | 2s | Session list cache TTL |
| `DefaultVerifyTimeout` | 5 min | Verify phase task timeout |
| `MaxRetryAfterWait` | 120s | Maximum retry-after header wait |
| `DefaultNvidiaBaseURL` | `https://integrate.api.nvidia.com/v1` | NVIDIA NIM API endpoint |
| `DefaultOpenRouterBaseURL` | `https://openrouter.ai/api/v1` | OpenRouter API endpoint |
| `DefaultZenBaseURL` | `https://opencode.ai/zen/v1` | Zen API endpoint |

## Build System

The `Makefile` provides these key targets:

| Target | Description |
|--------|-------------|
| `make build` | Optimized binary with ldflags (version, commit, date) |
| `make debug` | Debug binary with symbols (`-gcflags "all=-N -l"`) |
| `make test` | Race-enabled tests with coverage |
| `make lint` | golangci-lint with 5-minute timeout |
| `make check` | fmt + tidy + vet + test |
| `make cross` | Build for linux/darwin/windows x amd64/arm64 |
| `make release` | GoReleaser snapshot |

All binaries are compiled with `CGO_ENABLED=0` for maximum portability. Version info is injected via ldflags at build time.

## Key Design Decisions

1. **No CGO** -- Static binary, no dynamic library dependencies, trivial cross-compilation.
2. **Bubble Tea TUI** -- Elm-architecture with single-threaded `Update()` loop, preventing race conditions in state mutations.
3. **Embedded prompts** -- Workflow prompt templates are compiled into the binary via `//go:embed`, eliminating runtime file dependencies.
4. **Project-local sessions** -- Sessions live in `<project>/.m31a/` instead of a global directory, keeping each project's state isolated.
5. **Atomic writes** -- All file writes use temp-file-then-rename to prevent corruption on crash.
6. **Signal safety** -- SIGTERM/SIGINT are routed through Bubble Tea's `Send()` channel, respecting the single-threaded model.
