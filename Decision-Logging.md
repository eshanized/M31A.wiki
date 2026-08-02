# Decision Logging

M31 Autonomous (M31A) records every significant choice made by the engine in an in-memory decision log, providing full transparency into model selection, tool execution, retry strategy, and other autonomous decisions.

Source: [`internal/engine/decision/`](https://github.com/eshanized/M31A/tree/master/internal/engine/decision)

## Architecture

```mermaid
flowchart TD
    Engine[Workflow Engine] -->|Log| Logger[Decision Logger]
    Logger --> Channel[Channel<br/>cap 256]
    Logger --> Ring[Ring Buffer<br/>512 entries]
    Channel --> Drain[Background Drain]
    Drain --> Flush[Flush Buffer]
    Query[Query API] --> Logger
    Redact[Redact API] --> Logger
    Browser[Decisions Screen] --> Query

    style Engine fill:#e1f5fe
    style Logger fill:#fff3e0
    style Browser fill:#e8f5e9
```

## DecisionReceipt

**Source:** [`internal/engine/decision/receipt.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/decision/receipt.go)

Immutable record of a single decision:

```go
type DecisionReceipt struct {
    Timestamp    time.Time
    Decision     string       // what was decided
    Rationale    string       // why this decision was made
    Alternatives []string     // other options considered
    Cost         Cost         // tokens, duration, USD, attempts
    Category     Category     // classification
}

type Cost struct {
    Tokens      int
    DurationMs  int64
    USD         float64
    Attempts    int
    RetryCount  int
    StrategyIdx int
}
```

## Categories

| Category | Description | Example |
|----------|-------------|---------|
| `tool` | Tool selection and execution | "Selected Bash over Edit for multi-file refactor" |
| `model` | Model selection and fallback | "Fell back to Zen after OpenRouter rate limit" |
| `plan` | Plan generation and refinement | "Regenerated plan after coverage gate failure" |
| `retry` | Retry strategy | "Retried with exponential backoff after 429" |
| `intent` | Intent classification | "Classified as feature (complexity: moderate)" |
| `strategy` | General strategy | "Enabled self-healing for failed task T3" |
| `ambiguous` | Uncertain decisions | "Multiple valid approaches, chose cheapest" |

## Logger

**Source:** [`internal/engine/decision/logger.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/decision/logger.go)

Non-blocking logger with goroutine-backed channel and ring buffer overflow:

| Method | Description |
|--------|-------------|
| `Log(r DecisionReceipt)` | Non-blocking: tries channel first, falls back to ring buffer |
| `Flush()` | Synchronous return of all buffered decisions, resets buffers |
| `Snapshot()` | Returns copy without flushing |
| `Close()` | Signals shutdown, drains channel, flushes ring, waits for drain goroutine |

### Buffer Strategy

The logger uses a two-tier buffer to handle burst decisions without blocking the main thread:

1. **Channel (capacity 256):** Fast path. Most decisions land here.
2. **Ring buffer (512 entries):** Overflow path. When the channel is full (backpressure from drain), decisions land here.
3. **Flush buffer:** Accumulates decisions returned by `Flush()` or `Snapshot()`.

A background goroutine drains the channel into the flush buffer. On `Close()`, the drain is signaled and the goroutine exits cleanly.

## Query

**Source:** [`internal/engine/decision/query.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/decision/query.go)

Filter and search over decision log buffers:

```go
type Query struct {
    From       time.Time    // start time (zero = no lower bound)
    To         time.Time    // end time (zero = no upper bound)
    Categories []Category   // filter by categories (empty = all)
    Term       string       // text search (case-insensitive substring)
    Limit      int          // max results (0 = no limit)
}
```

| Function | Description |
|----------|-------------|
| `Find(decisions, q)` | Returns matching decisions sorted by timestamp ascending |
| `ByCategory(decisions)` | Groups decisions into `map[Category][]DecisionReceipt` |
| `CostSummary(decisions)` | Aggregates total tokens, USD, and duration across decisions |

## Redaction

**Source:** [`internal/engine/decision/redact.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/decision/redact.go)

Sensitive data is masked before persistence or display:

| Pattern | What is redacted | Replacement |
|---------|------------------|-------------|
| `apiKeyPattern` | API keys (sk-xxx, key-xxx) | `***REDACTED***` |
| `bearerPattern` | Bearer tokens | `Bearer ***REDACTED***` |
| `emailPattern` | Email addresses | `***@***.***` |
| `ipPattern` | IP addresses (v4/v6) | `***.***.***.***` |

| Function | Description |
|----------|-------------|
| `RedactReceipt(r)` | Returns a copy with sensitive data masked |
| `RedactString(s)` | Applies regex-based masking to a string |
| `RedactSlice(decisions)` | Batch redaction |
| `RedactJSON(jsonStr)` | Best-effort redaction on raw JSON |

## Browsing

Decisions can be browsed via the `/decisions` slash command, which opens Screen 33 (Decision Log Browser). The screen renders decisions from the workflow engine's decision logger with filtering by category and time range.

## Integration Points

Decision logging is integrated at these points in the workflow engine:

| Phase | What is logged |
|-------|----------------|
| Initialize | Project detection, code intelligence indexing |
| Discuss | Intent classification, question generation |
| Plan | Plan generation, chunking decisions, coverage gate results |
| Execute | Tool selection, self-healing triggers, task completion |
| Verify | Build/test results, bisect triggers |
| Runtime | Dev server lifecycle, smoke test results |
| Ship | Preflight results, commit creation, ledger entry |
