# Public Packages

The `internal/integrations/` and `internal/engine/` directories of M31 Autonomous (M31A) contain importable Go packages. The legacy `pkg/` directory was removed in v1.7.1 during architecture reorganization.

## arbitrage

**Source:** [`internal/integrations/arbitrage/arbitrage.go`](https://github.com/eshanized/M31A/blob/master/internal/integrations/arbitrage/arbitrage.go)

Model cost optimization engine. Scores task complexity, estimates token usage, and recommends the cheapest model that meets quality requirements.

### Task Classification

| Level | Estimated Tokens | Keywords |
|-------|-----------------|----------|
| Simple | 2,000 input + 1,000 output | fix, add, update, change, rename, typo, format |
| Moderate | 5,500 input + 2,750 output | implement, create, refactor, database, api, frontend |
| Complex | 14,000 input + 7,000 output | design, architect, migrate, rewrite, system, deploy |

Complexity is boosted one level when a task has more than 3 files or more than 3 dependencies.

### Key Types

```go
type Scorer struct {
    SimpleThreshold  int  // default 2000
    ComplexThreshold int  // default 8000
}

type CostEstimate struct {
    ModelID      string
    Provider     string
    InputCost    float64
    OutputCost   float64
    TotalCost    float64
    Currency     string
    InputTokens  int
    OutputTokens int
}

type ArbitrageRecommendation struct {
    RecommendedModel CostEstimate
    Alternatives     []CostEstimate
    Complexity       ComplexityLevel
    Savings          float64
    Reason           string
}
```

### Key Functions

| Function | Description |
|----------|-------------|
| `Score(task)` | Classify task complexity and estimate tokens |
| `EstimateTokens(complexity, task)` | Compute input/output token estimates |
| `CompareModels(models, inputTokens, outputTokens)` | Rank models by cost |
| `Recommend(models, task, threshold)` | Get best model recommendation |
| `ShouldArbitrage(current, alternative, threshold)` | Check if switching saves money |

For complex tasks, models with context windows ≤64K are rejected unless no alternative is within the price threshold.

## autodream

**Source:** [`internal/integrations/autodream/autodream.go`](https://github.com/eshanized/M31A/blob/master/internal/integrations/autodream/autodream.go)

Context consolidation engine. Compresses the oldest 50% of non-protected messages into a single memory segment to prevent context window overflow.

### Protected Messages

The following are never consolidated:
- First message (index 0) -- initial goal
- All system messages
- Messages with tool calls
- Tool result messages (`role="tool"`)
- Messages containing critical context (plans, task lists, acceptance criteria)
- Last 5 messages

### Consolidation Algorithm

1. Compute protected indices
2. Compute candidate indices (non-protected)
3. Select oldest 50% of candidates (ceiling)
4. Build summary using role-sampled content (~500 tokens)
5. Replace selected messages with a single `[AutoDream Context Summary]` system message

### Key Types

```go
type Consolidator struct {
    messages            []types.Message
    paused              bool
    lastConsolidation   time.Time
    totalConsolidations int
    consolidating       atomic.Bool  // reentrancy guard
}

type ConsolidationResult struct {
    Success         bool
    MessagesRemoved int
    TokensSaved     int
    DurationMs      int64
    Summary         string
    Error           string
}
```

### Reentrancy Guard

`Consolidate()` uses `atomic.Bool` with `CompareAndSwap` to prevent nested `/compress` calls from creating a double-summary state.

## bisect

**Source:** [`internal/engine/bisect/bisect.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/bisect/bisect.go)

Git bisect wrapper for finding the commit that introduced a bug.

### Algorithm

```mermaid
sequenceDiagram
    participant B as Bisect
    participant G as Git
    participant C as checkFn

    B->>G: bisect start
    B->>G: bisect good sessionStartHash
    B->>G: bisect bad headHash
    loop Until first bad commit
        G-->>B: current commit (HEAD)
        B->>C: checkFn()
        alt Pass
            B->>G: bisect good
        else Fail
            B->>G: bisect bad
        end
    end
    B->>G: bisect log → offending commit
    B->>G: diff offending^..offending
    B->>G: bisect reset (deferred)
```

Returns `BisectResult` with the offending commit hash and its diff.

### Key Types

```go
type BisectResult struct {
    OffendingCommit git.CommitInfo
    Diff            string
}

type GitRunner interface {
    Run(args ...string) (string, error)
}
```

## history

**Source:** [`internal/integrations/history/history.go`](https://github.com/eshanized/M31A/blob/master/internal/integrations/history/history.go)

Session history store. Tracks prompt history with frecent (frequent + recent) ranking for autocomplete and quick access. Uses an O(1) `textIndex` map for instant upsert lookups instead of linear scanning through entries.

## keychain

**Source:** [`internal/integrations/keychain/keychain.go`](https://github.com/eshanized/M31A/blob/master/internal/integrations/keychain/keychain.go)

OS keychain abstraction for secure API key storage. Three platform implementations:

| Platform | File | Backend |
|----------|------|---------|
| Linux | `keychain_linux.go` | D-Bus Secret Service + `pass` CLI fallback |
| macOS | `keychain_darwin.go` | `/usr/bin/security` (Keychain Access) |
| Windows | `keychain_windows.go` | Windows Credential Manager |

```go
type Keychain interface {
    Get(service string) (string, error)
    Set(service, value string) error
    Delete(service string) error
}
```

All keys are prefixed with `m31a/` and use account name `m31a`.

## ledger

**Source:** [`internal/integrations/ledger/ledger.go`](https://github.com/eshanized/M31A/blob/master/internal/integrations/ledger/ledger.go)

Cross-session learning ledger stored as a markdown table in `~/.m31a/LEDGER.md`.

### LedgerEntry

```go
type LedgerEntry struct {
    SessionID       string
    Timestamp       time.Time
    Model           string
    Provider        string
    ProjectType     string
    GoalKeywords    []string
    Framework       string
    TaskCount       int
    FailedTasks     int
    SkippedTasks    int
    CostEstimate    float64
    DurationMinutes int
    CommitCount     int
}
```

### Features

- Append-only writes (new entries appended, not full rewrite)
- Deduplication by SessionID (idempotency guard)
- Filtered queries by project type and keywords
- Aggregate statistics with mtime-based caching
- Truncation support (keep newest N entries)

### LedgerStats

```go
type LedgerStats struct {
    TotalSessions      int
    AvgTaskCount       float64
    AvgCost            float64
    AvgDurationMinutes float64
    TotalFailedTasks   int
    TopFailures        []string
    TopFrameworks      []string
    ByProjectType      map[string]int
}
```

## rollback

**Source:** [`internal/engine/rollback/rollback.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/rollback/rollback.go)

Commit-chain manager providing safe git reset operations.

### Reset Modes

| Mode | Description | Safety |
|------|-------------|--------|
| `SoftReset` | `git reset --soft` | Keeps changes staged |
| `HardReset` | `git reset --hard` | Creates backup branch first |
| `SafeReset` | `git reset --hard` + stash pop | Preserves uncommitted changes |

### Key Features

- Auto-stash before reset (dirty working tree protection)
- Backup branch creation (`m31a/rollback-backup-<timestamp>`) before hard reset
- Commit counting between two hashes
- Diff preview capped at 50,000 characters
- `onReset` callback for synchronizing TASKS.md state

### RollbackEntry

```go
type RollbackEntry struct {
    CommitInfo    git.CommitInfo
    Diff          string
    IsCurrent     bool
    HasCheckpoint bool
}
```

## metrics

**Source:** [`internal/integrations/metrics/`](https://github.com/eshanized/M31A/tree/master/internal/integrations/metrics)

Centralized session observability pipeline. Tracks tool execution, LLM token usage/cost, and workflow phase metrics with thread-safe collection and JSON persistence.

### Key Types

```go
type Collector struct {
    mu          sync.Mutex
    sessionID   string
    sessionsDir string
    metrics     *SessionMetrics
    enabled     bool
}

type SessionMetrics struct {
    SessionID string
    StartedAt time.Time
    Tools     []ToolMetric   // per-tool call count, success/fail, avg duration
    LLMs      []LLMMetric    // per-phase tokens, cost, interaction count
    Phases    []PhaseMetric  // per-phase duration, transitions, heal/bisect triggers
}
```

See [Metrics & Observability](Metrics) for detailed documentation.

## session

**Source:** [`internal/engine/session/`](https://github.com/eshanized/M31A/tree/master/internal/engine/session)

Full session lifecycle management. See [Session Management](Session-Management) for detailed documentation.

## taskrunner

**Source:** [`internal/engine/taskrunner/runner.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/taskrunner/runner.go)

Sequential and parallel task executor. Executes tasks from the plan phase respecting dependency order.

### Features

- Topological sort for dependency ordering
- Parallel execution within independent task groups (up to `DefaultMaxParallelTasks = 4`)
- Circular dependency detection
- Per-task timeout and error handling

## compaction

**Source:** [`internal/engine/compaction/compaction.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/compaction/compaction.go)

Automatic session compaction with LLM-based summarization. Monitors token usage against model context limits and generates structured summaries when usage exceeds the threshold.

### Algorithm

1. Estimate current token usage via `tokenEst.EstimateMessages()`
2. Check against threshold: `contextLength - outputReserve - buffer`
3. Split messages into head (to summarize) and recent (to keep verbatim)
4. Serialize head messages into compactable text
5. Generate summary via LLM using a structured template
6. Replace head with a single `[Compaction]` system message

### Key Types

```go
type Config struct {
    Auto       bool
    Buffer     int  // tokens reserved before compaction triggers (default 20000)
    KeepTokens int  // tokens of recent history to preserve verbatim (default 8000)
}

type Compactor struct { ... }

type Result struct {
    Compacted       bool
    TokensBefore    int
    TokensAfter     int
    Summary         string
    MessagesRemoved int
    DurationMs      int64
}
```

### Summary Template

The compaction produces structured summaries with sections: Goal, Constraints, Progress (Done/In Progress/Blocked), Key Decisions, Next Steps, Critical Context, and Relevant Files.

## coordinator

**Source:** [`internal/engine/coordinator/coordinator.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/coordinator/coordinator.go)

Concurrent session coordinator with demand coalescing. Manages execution of sessions identified by key, ensuring at most one drain is active per key.

### Demand Types

| Type | Description |
|------|-------------|
| `DemandRun` | Explicit drain — caller wants results |
| `DemandWake` | Advisory — new durable work may be available |

### Key Methods

| Method | Description |
|--------|-------------|
| `Run(key)` | Start an explicit drain; coalesces if already running |
| `Wake(key)` | Send advisory signal that new work may be available |
| `Interrupt(key)` | Stop the current drain for a key |
| `AwaitIdle(key)` | Block until no drain is active |
| `Complete(key)` | Signal drain finished; triggers pending rerun if any |
| `HasPending(key)` | Check if there is pending demand |

## retry

**Source:** [`internal/integrations/retry/policy.go`](https://github.com/eshanized/M31A/blob/master/internal/integrations/retry/policy.go)

Exponential backoff retry policy with error classification and retry-after header support.

### Error Classes

| Class | Retryable | Description |
|-------|-----------|-------------|
| `ErrorClassContextOverflow` | No | Context window exceeded |
| `ErrorClassRateLimit` | Yes | Rate limited (429) |
| `ErrorClassOverloaded` | Yes | Server overloaded (529) |
| `ErrorClassServerError` | Yes | Server error (5xx) |
| `ErrorClassNetwork` | Yes | Network error (connection, timeout, EOF) |
| `ErrorClassUnknown` | No | Unknown error |

### Default Policy

```go
Policy{
    MaxAttempts:   3,
    InitialDelay:  1 * time.Second,
    MaxDelay:      30 * time.Second,
    BackoffFactor: 2.0,
}
```

Supports `Retry-After` and `Retry-After-Ms` HTTP headers for server-directed backoff.

## skills

**Source:** [`internal/integrations/skills/`](https://github.com/eshanized/M31A/tree/master/internal/integrations/skills)

Skill discovery and loading for composable slash commands defined as Markdown files with YAML frontmatter.

### Skill Format

```markdown
---
name: my-skill
description: Does something useful
slash: true
---

Skill content (Markdown) goes here.
```

### Discovery

Skills are discovered from two locations (project-local takes precedence):

1. `<project>/.m31a/skills/` — project-local skills
2. `~/.m31a/skills/` — global skills

Discovery scans for:
- `SKILL.md` files inside subdirectories
- `*.md` files in the skills directory

### Key Types

```go
type Skill struct {
    Name        string
    Description string
    Slash       bool   // true = invokable as /skill-name
    Content     string // Markdown body
    Location    string // file path
}
```

## decision

**Source:** [`internal/engine/decision/`](https://github.com/eshanized/M31A/tree/master/internal/engine/decision)

In-memory decision logger with redaction. Records every significant choice made by the engine for transparency and debugging.

### Key Types

```go
type DecisionReceipt struct {
    Timestamp    time.Time
    Decision     string
    Rationale    string
    Alternatives []string
    Cost         Cost
    Category     Category
}

type Logger struct {
    // channel (cap 256) + ring buffer (512) + flush buffer
}
```

### Features

- Non-blocking logging via channel + ring buffer overflow
- Redaction of API keys, tokens, emails, and IP addresses
- Query by time range, category, and text term
- Browsable via `/decisions` slash command (Screen 33)

See [Decision Logging](Decision-Logging) for detailed documentation.

## context

**Source:** [`internal/integrations/context/`](https://github.com/eshanized/M31A/tree/master/internal/integrations/context)

Dynamic context registry for injecting real-time information into LLM conversations.

### Built-in Sources

| Source | Key | Content |
|--------|-----|---------|
| `DateTimeSource` | `core/datetime` | Current date/time |
| `EnvironmentSource` | `core/environment` | Working directory, shell, platform |
| `GitSource` | `core/git` | Current branch, last commit |
| `InstructionsSource` | `core/instructions` | AGENTS.md files (global + project) |

### Key Types

```go
type ContextSource interface {
    Key() string
    Load(ctx) (string, error)
    Render(value string) string
    RenderUpdate(old, new string) string
    RenderRemoval(value string) string
}

type Registry struct {
    sources []ContextSource
}
```

### Features

- Concurrent source loading (goroutine per source)
- Change detection with snapshot diffing
- Thread-safe via `sync.RWMutex`
- JSON-serializable snapshots for cross-session persistence

See [Context Registry](Context-Registry) for detailed documentation.
