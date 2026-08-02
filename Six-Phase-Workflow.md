# Seven-Phase Workflow

The workflow engine is the heart of M31 Autonomous (M31A). Every coding task is routed through seven phases, providing structured execution with verification, self-healing, and git integration.

Source: [`internal/engine/workflow/engine.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/engine.go)

## Phase Overview

```mermaid
flowchart LR
    I[Initialize] --> D[Discuss]
    D --> P[Plan]
    P --> E[Execute]
    E --> V[Verify]
    V --> S[Ship]

    I -. "Project detection,<br/>context building,<br/>code intelligence" .-> I
    D -. "LLM-based intent<br/>classification +<br/>clarifying questions" .-> D
    P -. "Optional research step +<br/>chunked planning for<br/>complex goals" .-> P
    E -. "Task execution with<br/>tool calls + self-healing" .-> E
    V -. "Build + test +<br/>coverage gates" .-> V
    S -. "Commit + ledger<br/>entry + preflight" .-> S
```

## Workflow Modes

The engine supports four modes that control which phases run:

| Mode | Phases | Use Case |
|------|--------|----------|
| `auto` (default) | Classifies prompt complexity and adapts | Most tasks |
| `full` | All 7 phases: Init, Discuss, Plan, Execute, Verify, Runtime, Ship | Complex features |
| `fast` | Skips Plan: Init, Discuss, Execute, Verify, Runtime, Ship | Simple fixes |
| `direct` | Skips Discuss, Plan, Verify: Init, Execute, Runtime, Ship | Trivial changes |

Mode is set via config (`features.workflow_mode`) or the `/agent-mode` command.

## Phase Details

### Phase 1: Initialize

**Source:** [`internal/engine/workflow/initialize.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/initialize.go)

- Detects project type (Go, Node.js, Rust, Python, Ruby) via marker files
- Builds project context: framework, structure, dependencies
- Creates a git commit hash snapshot for rollback baseline
- Runs code intelligence indexing (`internal/integrations/codeintel/`)
- Stores project state in the session

### Phase 2: Discuss

**Source:** [`internal/engine/workflow/discuss.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/discuss.go)

- LLM generates clarifying questions about the task
- Questions are presented to the user in the TUI
- User answers are collected and saved to the project state
- Supports Q&A timeout (configurable, default 300s)
- Can be skipped with empty answers

The discuss phase uses streaming to present questions in real-time. The TUI renders each question as it arrives and collects answers via interactive prompts.

#### Intent Classification

**Source:** [`internal/engine/workflow/intent.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/intent.go)

Before entering Discuss, the engine classifies the user's input intent using an LLM:

- Uses a 5-second timeout to avoid blocking
- Falls back to keyword-based `ClassifyPrompt()` on failure
- Returns an `IntentResult` with classified complexity and routing hints
- Determines whether to enter full, fast, or direct workflow mode

```mermaid
flowchart TD
    Input[User Input] --> IC{Intent Classification}
    IC -->|Complex| Full[Full Workflow<br/>Init→Discuss→Plan→Execute→Verify→Ship]
    IC -->|Moderate| Fast[Fast Workflow<br/>Init→Discuss→Execute→Verify→Ship]
    IC -->|Simple| Direct[Direct Workflow<br/>Init→Execute→Ship]
    IC -->|Timeout/Error| KB[Keyword Fallback]
    KB --> Full
    KB --> Fast
    KB --> Direct
```

### Phase 2.5: Research (Optional)

**Source:** [`internal/engine/workflow/research.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/research.go)

For complex goals, the engine runs a pre-plan research step:

- Investigates the codebase structure and existing patterns
- Identifies risks and potential challenges
- Surfaces relevant files and dependencies
- Output is injected into the plan context for better planning

### Phase 3: Plan

**Source:** [`internal/engine/workflow/plan.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/plan.go)

- LLM generates a structured implementation plan in markdown
- Plan includes: task breakdown, file predictions, acceptance criteria
- Plans are parsed into `Task` structs via [`internal/engine/workflow/plan_parser.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/plan_parser.go)
- Supports refinement: user feedback triggers plan regeneration (up to `MaxPlanRefinements = 5`)
- Plan content is saved to `STATE.md` in the session directory

#### Chunked Planning

**Source:** [`internal/engine/workflow/plan_chunk.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/plan_chunk.go)

For complex goals with many files, the engine uses chunked planning:

1. **Outline generation** — Creates a high-level `PlanOutline` with waves and task stubs
2. **Wave expansion** — Each wave is fleshed out into full tasks with acceptance criteria
3. **Incremental execution** — Waves execute sequentially, allowing later waves to benefit from earlier results

```mermaid
flowchart LR
    Goal[Complex Goal] --> Outline[Generate Outline]
    Outline --> W1[Wave 1]
    Outline --> W2[Wave 2]
    Outline --> W3[Wave 3]
    W1 --> E1[Execute Wave 1]
    E1 --> W2E[Expand Wave 2]
    W2E --> E2[Execute Wave 2]
    E2 --> W3E[Expand Wave 3]
    W3E --> E3[Execute Wave 3]
```

Chunking is triggered when:
- Goal is classified as `complex`
- Project has 30+ source files
- Threshold: 10+ tasks (configurable via `features.plan_chunk_threshold`)

Plan format (from [`prompts/plan-format.md`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/prompts/plan-format.md)):
- Task ID, description, action, category
- File predictions with create/modify/delete actions
- Dependencies between tasks
- Acceptance criteria per task

### Phase 4: Execute

**Source:** [`internal/engine/workflow/execute.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/execute.go)

- Tasks are executed in dependency order
- Each task sends tool calls to the LLM (Bash, FileRead, FileWrite, Edit, etc.)
- Tool results are fed back to the LLM for iterative refinement
- Self-healing: failed tasks are retried up to `MaxHealAttempts` (2) times
- Task runner supports parallel execution within independent groups (up to `DefaultMaxParallelTasks = 4`)
- Each completed task creates a git commit

The execute phase uses `streamLLMWithTools()` which sends tool definitions to the LLM and parses native tool_call chunks from the SSE stream. Tool calls are accumulated by index and finalized into structured `ToolCall` objects.

### Phase 5: Verify

**Source:** [`internal/engine/workflow/verify.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/verify.go)

- Runs build commands (auto-detected or configured)
- Runs test suites
- Checks file existence for predicted files
- Validates syntax of modified files
- Reports per-task pass/fail status
- Failed tasks can trigger self-healing loops

#### Coverage Gates

**Source:** [`internal/engine/workflow/coverage_gates.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/coverage_gates.go)

Verification includes coverage gate checks:
- Validates that acceptance criteria are met (grep-verifiable)
- Checks file creation/modification predictions
- Runs quality checks via [`internal/engine/workflow/execute_quality.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/execute_quality.go)
- Generates a structured verification report via [`internal/engine/workflow/verify_report.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/verify_report.go)

Verification commands are auto-detected based on project type:
| Project Type | Build Command | Test Command |
|-------------|---------------|-------------|
| Go | `go build ./...` | `go test ./...` |
| Node.js | `npm run build` | `npm test` |
| Rust | `cargo build` | `cargo test` |
| Python | `python -m build` | `pytest` |

Custom commands can be set in `[verify]` config section.

### Phase 6: Ship

**Source:** [`internal/engine/workflow/ship.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/ship.go)

- Runs preflight checks via [`internal/engine/workflow/ship_preflight.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/ship_preflight.go)
- Creates final git commit with all verified changes
- Generates structured commit message from the plan
- Appends a ledger entry with session metrics
- Uses platform-specific file locking (Unix: `flock`, Windows: direct write)
- Computes diff statistics via [`internal/engine/workflow/diff_summary.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/diff_summary.go)
- Reports commit count and changed files

#### Diff Summaries

**Source:** [`internal/engine/workflow/diff_summary.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/diff_summary.go)

After each commit, the engine captures a structured diff summary:

```go
type DiffSummary struct {
    Additions   int               // total lines added
    Deletions   int               // total lines deleted
    FilesChanged int              // total files modified
    StatusMap   map[string]string // file → status (A/M/D)
}
```

Uses `git diff --numstat` for additions/deletions and `git diff --name-status` for file status classification.

### Phase 7: Runtime Verification (Optional)

**Source:** [`internal/engine/workflow/runtime.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/runtime.go)

For web projects, the engine can verify the application runs correctly at runtime:

1. **Dev server lifecycle** — Starts a development server (e.g., `npm run dev`) using the `DevServer` tool with process group cleanup
2. **Port readiness** — Polls the server port until it accepts connections (configurable timeout, default 30s)
3. **Smoke tests** — Runs HTTP endpoint validation via the `HTTPCheck` tool:
   - Configurable routes, methods, expected status codes
   - Positive and negative content assertions
   - Response timing and body size checks
4. **Cleanup** — Stops the dev server and reports results

```mermaid
flowchart LR
    Start[Start Runtime Phase] --> Server[Start Dev Server]
    Server --> Ready{Port Ready?}
    Ready -->|Yes| Tests[Run Smoke Tests]
    Ready -->|No| Timeout[Timeout Error]
    Tests --> Results[Runtime Summary]
    Results --> Cleanup[Stop Dev Server]
```

```go
type RuntimeSummary struct {
    ProjectType string            `json:"project_type"`
    ServerURL   string            `json:"server_url"`
    ServerReady bool              `json:"server_ready"`
    Tests       []SmokeTestResult `json:"tests"`
    TotalPassed int               `json:"total_passed"`
    TotalFailed int               `json:"total_failed"`
    DurationMs  int64             `json:"duration_ms"`
}
```

### Agent Switching

**Source:** [`internal/engine/workflow/agent_switch.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/agent_switch.go)

After plan completion, the engine can suggest switching from a planner agent to a builder agent:

1. Plan content is written to `.m31a/plans/<session-id>.md`
2. An `AgentSwitchMsg` is emitted with the from/to agent profiles
3. A synthetic user message is created instructing the builder agent to execute the plan
4. Agent profiles (via [`internal/tools/subagent/profile.go`](https://github.com/eshanized/M31A/blob/master/internal/tools/subagent/profile.go)) control system prompts, tool access, and model assignment per agent type

## Phase Transitions

Transitions are validated via an explicit state machine:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Initialize
    Initialize --> Discuss
    Initialize --> Execute
    Initialize --> Idle
    Discuss --> Plan
    Discuss --> Execute
    Discuss --> Idle
    Plan --> Execute
    Plan --> Plan
    Plan --> Discuss
    Plan --> Idle
    Execute --> Verify
    Execute --> Ship
    Execute --> Idle
    Verify --> Runtime
    Verify --> Ship
    Verify --> Execute
    Verify --> Idle
    Runtime --> Ship
    Runtime --> Execute
    Runtime --> Idle
    Ship --> Idle
    Idle --> [*]
```

### Oscillation Guard

Plan-to-Discuss cycles are capped at 3 (`maxDiscussPlanCycles`) to prevent infinite oscillation. The counter resets when the workflow moves to Execute, Ship, or Idle.

## Prompt Templates

All prompts are embedded markdown files loaded at engine creation:

| File | Purpose |
|------|---------|
| `prompts/base.md` | Base system prompt (cached for session lifetime) |
| `prompts/tool-use.md` | Tool usage instructions for the LLM |
| `prompts/plan-format.md` | Plan output format specification |
| `prompts/execute-task.md` | Task execution instructions |
| `prompts/discuss-questions.md` | Discuss phase question format |
| `prompts/self-heal.md` | Self-healing instructions for failed tasks |
| `prompts/demonstration-format.md` | Demonstration output format |
| `prompts/autonomous.md` | Autonomous mode instructions |
| `prompts/context-awareness.md` | Context awareness instructions |
| `prompts/code-quality.md` | Code quality standards |
| `prompts/code-intelligence.md` | Code intelligence integration |

Source: [`internal/engine/workflow/prompts/`](https://github.com/eshanized/M31A/tree/master/internal/engine/workflow/prompts)

## Per-Phase Model Assignment

Each workflow phase can use a different model, checked in priority order:

1. **Per-phase overrides** set interactively via the TUI model picker (`SetPhaseModel`)
2. **AgentsConfig** from `config.toml` (`[agents]` section)
3. **Global default** (`cfg.Agents.Default`)
4. **Engine's active model** (fallback)

This allows, for example, using a cheap model for Discuss and Plan, and a powerful model for Execute and Verify.

## Budget Tracking

When `features.budget_limit_usd` is set, the engine tracks cumulative cost across all phases using atomic operations. Each phase checks the budget before executing:

```go
if cost >= cfg.Features.BudgetLimitUSD {
    return error("budget limit exceeded")
}
```

Cost is accumulated from the `Cost` field of each `PhaseResult`, stored as bits in a `uint64` for lock-free atomic updates.

## Knowledge System

**Source:** [`internal/engine/workflow/knowledge.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/knowledge.go), [`internal/engine/workflow/knowledge_context.go`](https://github.com/eshanized/M31A/blob/master/internal/engine/workflow/knowledge_context.go)

Cross-session project knowledge that improves code understanding over time. The engine accumulates conventions, patterns, facts, and per-file intelligence across sessions.

### Knowledge Types

| Type | Purpose | Cap |
|------|---------|-----|
| `Convention` | Detected coding conventions (naming, structure) | 50 |
| `Pattern` | Observed architectural patterns | 50 |
| `Fact` | Learned facts from previous sessions | 100 |
| `FileKnowledge` | Per-file metadata (complexity, language, hotness) | 200 |

### Convention Detection

The `DetectConventions()` function analyzes file naming patterns in the project to identify:
- snake_case, kebab-case, camelCase preferences
- File organization patterns
- Package naming conventions

### Dynamic Context Registry

**Source:** [`internal/integrations/context/`](https://github.com/eshanized/M31A/tree/master/internal/integrations/context)

Bridges the Knowledge system with the code intelligence indexer via `DynamicContextRegistry`:
- 5-minute refresh interval
- Loads from codeintel's ProjectSummary
- Injects knowledge into LLM context via `FormatContext()`

### Context Sources

| Source Key | Purpose |
|------------|---------|
| `core/datetime` | Current date/time |
| `core/environment` | Working directory, shell, platform |
| `core/git` | Current branch and last commit |
| `core/instructions` | AGENTS.md files (global + project-level) |

See [Knowledge System](Knowledge-System) and [Context Registry](Context-Registry) for details.

## Decision Logging

**Source:** [`internal/engine/decision/`](https://github.com/eshanized/M31A/tree/master/internal/engine/decision)

In-memory decision logger that records every significant choice made by the engine (model selection, tool execution, retry strategy, etc.) for transparency and debugging.

### Decision Categories

| Category | Description |
|----------|-------------|
| `tool` | Tool selection and execution decisions |
| `model` | Model selection and fallback decisions |
| `plan` | Plan generation and refinement decisions |
| `retry` | Retry strategy decisions |
| `intent` | Intent classification decisions |
| `strategy` | General strategy decisions |
| `ambiguous` | Ambiguous or uncertain decisions |

### Features

- **Non-blocking:** Channel-based (capacity 256) with ring buffer overflow (512 entries)
- **Redaction:** API keys, bearer tokens, emails, and IP addresses are masked before persistence
- **Query:** Filter by time range, category, text term, and limit
- **Browsing:** Accessible via `/decisions` slash command (Screen 33)

See [Decision Logging](Decision-Logging) for details.

## Self-Healing

When a task fails verification, the engine can attempt self-healing:

1. The failed task's error output is sent back to the LLM
2. The LLM generates a fix using tool calls
3. The fix is verified again
4. Up to `MaxHealAttempts` (2) retries before marking as `StatusUnrecoverable`

Self-healing is triggered automatically during Execute phase and can also be triggered manually via `HealTask(taskID)`.
