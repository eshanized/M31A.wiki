# M31 Autonomous Wiki

Welcome to the comprehensive documentation for **M31 Autonomous** (M31A) -- the terminal-native AI coding agent that ships, not just suggests.

## What is M31A?

M31 Autonomous is a terminal-based AI coding agent written in Go. Unlike browser-bound assistants, it runs inside your shell, owns a six-phase workflow end-to-end -- **Initialize, Discuss, Plan, Execute, Verify, Ship** -- and commits verified changes to your git tree. One static binary, zero telemetry, any POSIX shell.

## Wiki Pages

### Getting Started

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, first run, and basic setup |
| [Configuration](Configuration) | All configuration options with examples |
| [Slash Commands](Slash-Commands) | Complete command reference |
| [Keybindings](Keybindings) | Keyboard shortcuts, leader keys, and mouse support |

### Core Systems

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | High-level system design and module layout |
| [Six-Phase Workflow](Six-Phase-Workflow) | The Initialize-Discuss-Plan-Execute-Verify-Ship engine |
| [Tools System](Tools-System) | Built-in tools, dispatcher, permissions, and security |
| [Provider System](Provider-System) | LLM providers, model cache, fallback, and SSE streaming |
| [NVIDIA NIM Provider](NVIDIA-NIM-Provider) | NVIDIA NIM integration, setup, and configuration |
| [Subagents](Subagents) | Parallel subagent system with git worktree isolation |
| [Task Runner](Task-Runner) | Dependency-aware task scheduler with parallel execution |
| [Prompt System](Prompt-System) | Embedded prompt templates and plan parsing |

### Code Intelligence

| Page | Description |
|------|-------------|
| [Code Intelligence](Code-Intelligence) | Source parsing, import graphs, symbol indexing, relevance scoring |
| [CodeComplexity Tool](CodeComplexity-Tool) | Codebase complexity analysis and reporting |
| [Token Estimation](Token-Estimation) | tiktoken-based counting, EMA calibration, context warnings |
| [Git Integration](Git-Integration) | Git operations wrapper: commits, diffs, branches, stashing |

### UI and Interaction

| Page | Description |
|------|-------------|
| [Terminal UI](Terminal-UI) | Bubble Tea TUI: 31 screens, 40+ components, themes, and layout |
| [Command Palette](Command-Palette) | Full-screen searchable command browser |
| [Chat History](Chat-History) | Scrollable session message browser |
| [Mouse Support](Mouse-Support) | Mouse wheel, click, and scrollbar interaction |
| [Session Management](Session-Management) | Sessions, checkpoints, persistence, and resume |
| [Prompt History](Prompt-History) | Frecent prompt history with scoring and autocomplete |

### Infrastructure

| Page | Description |
|------|-------------|
| [Public Packages](Public-Packages) | Importable `pkg/` packages: ledger, rollback, bisect, arbitrage, metrics, etc. |
| [Metrics & Observability](Metrics) | Session observability pipeline: tool, LLM, and phase metrics |
| [Security Model](Security-Model) | Permission system, keychain, sandboxing, and SSRF protection |
| [Error Handling](Error-Handling) | Sentinel errors and user-friendly error messages |
| [Logging](Logging) | Structured logging with JSON output and daily rotation |
| [File Utilities](File-Utilities) | Atomic file writes for crash-safe persistence |
| [Development Guide](Development-Guide) | Building, testing, linting, and contributing |

## Quick Links

- [GitHub Repository](https://github.com/eshanized/M31A)
- [Source Code](https://github.com/eshanized/M31A/tree/master)
- [Issue Tracker](https://github.com/eshanized/M31A/issues)
- [Contributing Guide](https://github.com/eshanized/M31A/blob/master/CONTRIBUTING.md)
- [Security Policy](https://github.com/eshanized/M31A/blob/master/SECURITY.md)

## Project Status

**v1.1.0** -- NVIDIA NIM provider, command palette, mouse support, sidebar overhaul, LLM-based intent classification, plan chunking, research phase, session observability metrics, and 40+ fixes. Algorithmic efficiency upgrades across codeintel, tools, and TUI subsystems. Cross-platform support (Linux, macOS, Windows).
