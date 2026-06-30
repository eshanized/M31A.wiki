# Context Registry

M31 Autonomous (M31A) uses a dynamic context registry to inject real-time information into LLM conversations. The registry manages ordered context sources, detects changes between reconciliations, and emits system messages when context shifts.

Source: [`internal/context/`](https://github.com/eshanized/M31A/tree/master/internal/context)

## Architecture

```mermaid
flowchart TD
    Sources[Context Sources] --> Registry[Registry]
    Registry -->|LoadAll| Snapshot[Snapshot]
    Registry -->|Reconcile| Changes[Changes]
    Changes -->|Emit| TUI[TUI System Messages]
    Snapshot -->|Persist| Disk[Session Disk]

    style Registry fill:#e1f5fe
    style Changes fill:#fff3e0
    style TUI fill:#e8f5e9
```

## ContextSource Interface

Every context source implements this interface:

```go
type ContextSource interface {
    Key() string                              // stable identifier
    Load(ctx) (string, error)                 // fetch current value
    Render(value string) string               // format for system prompt
    RenderUpdate(old, new string) string       // format change notification
    RenderRemoval(value string) string         // format removal notification
}
```

## Built-in Sources

| Source | Key | Content | Update Format |
|--------|-----|---------|---------------|
| `DateTimeSource` | `core/datetime` | Current date/time | "Time updated: [new]" |
| `EnvironmentSource` | `core/environment` | Working directory, shell, platform | "Environment changed: [new]" |
| `GitSource` | `core/git` | Current branch, last commit | "Git state changed: [new]" |
| `InstructionsSource` | `core/instructions` | AGENTS.md files (global + project) | "Instructions updated: [new]" |

### InstructionsSource

Discovers and renders AGENTS.md files from two locations:
1. **Global:** `~/.m31a/AGENTS.md`
2. **Project-level:** Walked from repository root to working directory

Both are combined and rendered as a single context value.

## Registry

**Source:** [`internal/context/registry.go`](https://github.com/eshanized/M31A/blob/master/internal/context/registry.go)

Thread-safe container of context sources:

```go
type Registry struct {
    mu      sync.RWMutex
    sources []ContextSource
}
```

### Key Methods

| Method | Description |
|--------|-------------|
| `NewRegistry(sources...)` | Create registry with initial sources |
| `Add(source)` | Register a new source |
| `LoadAll(ctx)` | Load all sources concurrently (goroutine per source), returns snapshot map |
| `Reconcile(ctx, previous)` | Compare current vs previous snapshot, return changes |

### Concurrency

`LoadAll` launches one goroutine per source for parallel loading. This ensures slow sources (e.g., git commands) don't block fast ones (e.g., datetime).

## Snapshot

**Source:** [`internal/context/snapshot.go`](https://github.com/eshanized/M31A/blob/master/internal/context/snapshot.go)

JSON-serializable snapshot for change detection persistence:

```go
type Snapshot struct {
    State map[string]string
}
```

| Function | Description |
|----------|-------------|
| `NewSnapshot(state)` | Create snapshot from state map |
| `Encode()` | Serialize to JSON |
| `DecodeSnapshot(data)` | Deserialize from JSON |

Snapshots are persisted to disk for cross-session change detection.

## Change Detection

### Change Types

| Type | Description |
|------|-------------|
| `ChangeAdded` | New context source appeared |
| `ChangeUpdated` | Existing source value changed |
| `ChangeRemoved` | Source was removed |

### Change Structure

```go
type Change struct {
    Key     string
    Type    ChangeType
    Content string
}
```

### Reconciliation Flow

1. Load current state from all sources (`LoadAll`)
2. Compare with previous snapshot
3. Detect additions, updates, and removals
4. Return sorted changes (by key for deterministic output)
5. Changes are emitted as system messages in the TUI

## Integration Points

| Component | How It Uses the Registry |
|-----------|-------------------------|
| Workflow Engine | Injects context into LLM system prompt via `FormatContext()` |
| TUI | Receives `ContextChange` messages for user notification |
| Session Manager | Persists snapshots for cross-session detection |
| Knowledge System | `DynamicContextRegistry` wraps the registry with knowledge sources |

## Usage in System Prompt

The registry's values are formatted and injected into the LLM system prompt:

```markdown
## Context

### core/datetime
2026-06-30T14:30:00Z

### core/environment
Working directory: /home/user/project
Shell: /bin/bash
Platform: linux

### core/git
Branch: main
Last commit: abc1234 feat: add new feature

### core/instructions
# AGENTS.md
- Use conventional commits
- All files must have tests
- Run `make lint` before committing
```

## Thread Safety

All registry operations are protected by `sync.RWMutex`:
- `LoadAll` acquires read lock during source iteration
- `Add` acquires write lock
- `Reconcile` acquires read lock for comparison
- Concurrent reads are safe; writes are serialized
