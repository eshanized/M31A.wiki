# Terminal UI

M31 Autonomous's (M31A) terminal interface is built with [Bubble Tea](https://github.com/charmbracelet/bubbletea), following the Elm architecture with a single-threaded `Update()` loop. The TUI provides 33 distinct screens, 40+ reusable components, and 11 themes.

## Architecture

```
cmd/m31a/main.go
    │
    ▼
tea.NewProgram(AppState)
    ├── Init()     → startup commands
    ├── Update()   → message routing, state transitions
    └── View()     → screen rendering
```

**Source:** [`internal/tui/app.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/app.go)

## App State

**Source:** [`internal/tui/app_state.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/app_state.go)

`AppState` is the root Bubble Tea model containing:

| Field | Type | Purpose |
|-------|------|---------|
| `screen` | `Screen` enum | Active screen identifier |
| `config` | `*config.Config` | Runtime configuration |
| `registry` | `*provider.Registry` | LLM provider registry |
| `dispatcher` | `*tools.Dispatcher` | Tool dispatcher |
| `sessionManager` | `*session.Manager` | Session lifecycle |
| `workflowEngine` | `*workflow.Engine` | Workflow orchestration |
| `replModel` | `*ReplModel` | REPL screen model |
| `sidebarModel` | `*SidebarModel` | Sidebar panel |
| `themeManager` | `*theme.Manager` | Theme management |
| Various screen models | | Model selector, settings, plan, diff, etc. |

## Screens

| Screen | Source | Description |
|--------|--------|-------------|
| `ScreenREPL` | [`repl_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/repl_model.go) | Main chat interface |
| `ScreenFirstRun` | [`firstrun_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/firstrun_model.go) | Initial API key setup |
| `ScreenModelSelector` | [`modelselector_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/modelselector_model.go) | Fuzzy model search |
| `ScreenSettings` | [`settings_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/settings_model.go) | Config editor with tabs |
| `ScreenConfig` | [`config_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/config_model.go) | Full config.toml editor |
| `ScreenPlan` | [`plan_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/plan_model.go) | Plan viewer and refiner |
| `ScreenExecute` | [`execute_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/execute_model.go) | Task execution view |
| `ScreenVerify` | [`verify_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/verify_model.go) | Verification results |
| `ScreenShip` | [`ship_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/ship_model.go) | Ship phase view |
| `ScreenDiff` | [`diff_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/diff_model.go) | Git diff viewer |
| `ScreenRollback` | [`rollback_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/rollback_model.go) | Commit rollback browser |
| `ScreenResume` | [`resume_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/resume_model.go) | Session resume picker |
| `ScreenDashboard` | [`dashboard_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/dashboard_model.go) | Workflow dashboard |
| `ScreenMetrics` | [`metrics_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/metrics_model.go) | Session analytics |
| `ScreenLedger` | [`ledger_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/ledger_model.go) | Learning ledger |
| `ScreenFileExplorer` | [`fileexplorer_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/fileexplorer_model.go) | File tree browser |
| `ScreenChatHistory` | [`chathistory_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/chathistory_model.go) | Message history browser |
| `ScreenBisect` | [`bisect_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/bisect_model.go) | Model response comparison |
| `ScreenDiscuss` | [`discuss_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/discuss_model.go) | Discuss Q&A interface |
| `ScreenHelp` | [`help_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/help_model.go) | Keybinding help |
| `ScreenThemePicker` | [`themepicker_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/themepicker_model.go) | Theme selection |
| `ScreenToolDetail` | [`tooldetail_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/tooldetail_model.go) | Tool detail view |
| `ScreenSessionDetail` | [`sessiondetail_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/sessiondetail_model.go) | Session detail view |
| `ScreenConfirmQuit` | [`confirmquit_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/confirmquit_model.go) | Quit confirmation |
| `ScreenNotification` | [`notification_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/notification_model.go) | Notification center |
| `ScreenGhostPicker` | [`ghostpicker_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/ghostpicker_model.go) | Ghost write file picker |
| `ScreenGhostOutput` | [`ghostoutput_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/ghostoutput_model.go) | Ghost write output |
| `ScreenSubagents` | [`subagents_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/subagents_model.go) | Subagent manager |
| `ScreenPhaseModelPicker` | [`phasemodelpicker.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/phasemodelpicker.go) | Per-phase model assignment |
| `ScreenCommandPalette` | [`commandpalette_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/commandpalette_model.go) | Full-screen searchable command browser with split-panel layout |
| `ScreenRuntimeCheck` | [`runtime_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/runtime_model.go) | Runtime verification results |
| `ScreenHome` | [`home_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/home_model.go) | Landing screen with logo, prompt, and tips |
| `ScreenDecisions` | [`app_view.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/app_view.go) | Decision log browser |

## Components

**Source:** [`internal/tui/components/`](https://github.com/eshanized/M31A/tree/master/internal/tui/components)

40+ reusable UI components:

| Component | Purpose |
|-----------|---------|
| `badge.go` | Status badges with color coding |
| `bash_renderer.go` | Syntax-highlighted bash command output |
| `breadcrumb.go` | Navigation breadcrumbs |
| `card.go` | Content cards with borders |
| `codeblock.go` | Code blocks with syntax highlighting |
| `confirm.go` | Confirmation dialogs |
| `datatable.go` | Tabular data display |
| `divider.go` | Visual dividers |
| `dropdown.go` | Dropdown menus |
| `file_renderers.go` | File content renderers |
| `filetree.go` | File tree with expand/collapse |
| `filterchips.go` | Filter chip selectors |
| `logo.go` | Application logo rendering |
| `message.go` | Chat message rendering (markdown) |
| `metriccard.go` | Metric display cards |
| `notification_list.go` | Notification list with auto-expiry |
| `permission.go` | Permission modal |
| `progress.go` | Progress bars |
| `question.go` | Question/option picker |
| `search.go` | Search input |
| `sparkline.go` | Sparkline charts |
| `special_renderers.go` | Special content renderers |
| `spinner.go` | Loading spinners (multiple styles) |
| `splitpane.go` | Split pane layout |
| `starfield.go` | Animated starfield background |
| `statrow.go` | Statistics row display |
| `syntax.go` | Syntax highlighting (Chroma-based) |
| `tabbar.go` | Tab bar navigation |
| `taskgraph.go` | Task dependency graph visualization |
| `thinking.go` | Thinking/reasoning block display |
| `timeline.go` | Event timeline |
| `toolcard.go` | Tool execution cards |
| `toolrenderers.go` | Tool-specific renderers |
| `truncate.go` | Text truncation helpers |
| `workflow_phasebar.go` | Workflow phase progress bar |

## Theme System

**Source:** [`internal/tui/theme/`](https://github.com/eshanized/M31A/tree/master/internal/tui/theme)

| File | Purpose |
|------|---------|
| `theme.go` | Theme struct with all color/style definitions |
| `registry.go` | Theme registry with named themes |
| `colors.go` | Color palette definitions |
| `borders.go` | Border style definitions |
| `shadow.go` | Shadow effect rendering |
| `tabs.go` | Tab styling |
| `unicode.go` | Unicode character constants |
| `tokens.go` | Core color palette (42 constants): backgrounds, borders, text, accent, semantic, diff |
| `tokens_spacing.go` | Spacing scale and padding constants |
| `tokens_typography.go` | Pre-computed lipgloss styles for text rendering |
| `tokens_elevation.go` | Elevation level constants for visual hierarchy |
| `tokens_motion.go` | Animation duration constants (50ms-500ms) |
| `tokens_semantic.go` | 170+ component styles organized by category (typography, buttons, cards, badges, etc.) |

### Theme Modes

| Mode | Description |
|------|-------------|
| `ModeDark` | Dark theme (default) |
| `ModeLight` | Light theme |
| `ModeAuto` | Auto-detect from terminal |

Built with [Lip Gloss](https://github.com/charmbracelet/lipgloss) for declarative styling. See [Design Tokens](Design-Tokens) for the full design system reference.

## Layout System

**Source:** [`internal/tui/layout/`](https://github.com/eshanized/M31A/tree/master/internal/tui/layout)

A CSS Flexbox-inspired layout system with responsive breakpoints.

| File | Purpose |
|------|---------|
| `constraints.go` | Core primitives: Box, FlexDirection, Align, Insets, Renderer interface |
| `solver.go` | Layout solver: recursively resolves Box tree to rendered string (3-pass: fixed, flex, render) |
| `box.go` | Convenience functions: RenderBox, RenderCard, SplitHorizontal, SplitVertical, FitContent |
| `stack.go` | Z-order layer compositing: RenderStack, RenderDimmedOverlay, RenderModalOverlay |
| `page.go` | Unified page layout: header + content + footer (RenderPage, BuildHeader, BuildFooter) |
| `responsive.go` | Responsive breakpoints: UltraNarrow (<40), Compact (40-59), Standard (60-79), Full (>=80) |
| `minscreen.go` | Minimum screen handling: RenderTooNarrow, RenderOverlay |
| `page.go` | Context meter with sparkline, 3-zone header/footer composition |

See [Layout Engine](Layout-Engine) for the full layout system reference.

## Streaming Infrastructure

**Source:** [`internal/tui/streaming/`](https://github.com/eshanized/M31A/tree/master/internal/tui/streaming)

| File | Purpose |
|------|---------|
| `agent_loop.go` | Agent loop streaming with tool execution |
| `streaming.go` | Core streaming response rendering |

The streaming system:
1. Receives `StreamChunk` from the provider
2. Renders text deltas incrementally
3. Accumulates tool_call chunks
4. Updates thinking duration display
5. Handles usage tracking

## REPL Model

The REPL is the primary interaction surface. It supports:

**Source:** [`internal/tui/repl.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/repl.go) and related files

| Feature | Source |
|---------|--------|
| Message history | `repl_model.go` |
| Streaming display | `repl_stream.go` |
| Thinking blocks | `repl_thinking.go` |
| Mouse support | `repl_mouse.go` |
| Scrollbar | `repl_scrollbar.go` |
| Quick actions | `repl_quickactions.go` |
| Welcome screen | `repl_welcome.go` |
| Footer | `repl_footer.go` |
| Clipboard | `repl_clipboard.go` |
| State management | `repl_state.go` |
| Slash commands | `repl_commands.go` |

## Command Palette

**Source:** [`internal/tui/cmdpalette.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/cmdpalette.go), [`internal/tui/commandpalette_model.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/commandpalette_model.go)

Press `Ctrl+P` to open. All registered slash commands appear with fuzzy search. Features a split-panel layout with searchable command list on the left and detail panel on the right.

## Mouse Support

**Source:** [`internal/tui/repl_mouse.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/repl_mouse.go)

Full mouse interaction is supported across all viewport-based screens:

| Event | Action |
|-------|--------|
| Scroll wheel | Scroll viewport content (REPL, plan, execute, verify, ship, ledger, chat history) |
| Left-click on viewport | Focus textarea + mark user-scrolled |
| Left-click on overlay | Select slash-suggestion or mention-suggestion item |
| Scrollbar drag | Drag-scroll the viewport via scrollbar thumb |

Mouse support is enabled via `tea.MouseAll` in the program options. The REPL model dispatches mouse events to the appropriate handler based on coordinates and UI state.

## Accessibility

**Source:** [`internal/tui/a11y/`](https://github.com/eshanized/M31A/tree/master/internal/tui/a11y)

Terminal emulator detection and screen reader support via iTerm2 OSC 1337 protocol.

| File | Purpose |
|------|---------|
| `terminal.go` | Terminal type detection (iTerm2, Kitty, WezTerm, Alacritty, Windows Terminal, tmux, SSH) |
| `announce.go` | Screen reader announcements: Announce, DescribeElement, RegionStart/End |

Features:
- Singleton terminal detection via `TERM_PROGRAM`, `TERM`, `SSH_CONNECTION`, `TMUX` env vars
- Feature-gating: OSC 1337, semantic labels, and regions only emitted to capable terminals
- Screen reader status messages via `SetStatusMessage` OSC 1337 escape
- Element descriptions via `SetSemanticLabel` for semantic labeling
- Region annotation via `PushRegion`/`PopRegion` for structured content

See [Accessibility](Accessibility) for details.

## App Infrastructure

### Screen Routing

**Source:** [`internal/tui/app_routing.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/app_routing.go)

Table-driven screen dispatch using `map[Screen]screenUpdateFunc`. Replaces a monolithic switch statement with a routing map. Adding a new screen requires registering a single closure.

| Function | Purpose |
|----------|---------|
| `initScreenUpdaters()` | Builds routing map with 33 screen closures |
| `forwardMsgToScreen(msg)` | Dispatches messages to current screen |
| `forwardMouseToScreen(msg)` | Mouse routing with sidebar click interception |
| `routeKeyToScreen(msg)` | Keyboard routing with permission overlay handling |

### Handler Decomposition

**Source:** [`internal/tui/app_handlers*.go`](https://github.com/eshanized/M31A/tree/master/internal/tui)

The monolithic `Update()` is decomposed into 6 per-concern handler files:

| File | Handles |
|------|---------|
| `app_handlers.go` | Agent loop messages (stream, tool start/done, iteration, compression) |
| `app_handlers_misc.go` | Subagent events, chat history, phase model picking, toasts, sidebar |
| `app_handlers_config.go` | Config reload, settings saved, factory reset |
| `app_handlers_provider.go` | Health checks, provider fallback, model catalog, model selection |
| `app_handlers_workflow.go` | Task/tool lifecycle, self-heal, phase transitions, bisect |
| `app_handlers_tick.go` | Animation ticks and screen transition advancement |

### Channel-Based Event Emission

**Source:** [`internal/tui/app_channel.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/app_channel.go)

Bridges workflow engine goroutines to Bubble Tea's single-threaded update loop:

| Constant/Type | Value | Purpose |
|---------------|-------|---------|
| `ChannelCap` | 512 | Workflow-to-TUI emitter buffer (~64s at 8 events/sec) |
| `maxRetries` | 3 | Send attempts before counting as dropped |
| `retryBackoff` | 5ms | Fixed delay between retries |
| `maxDrainPerTick` | 4 | Max messages drained per high-load cycle |
| `DropCounter` | atomic.Int64 | Tracks dropped messages for observability |

## Workflow Integration

The TUI drives the workflow engine via `RunPhaseCmd()`:

```
User types "/workflow"
    │
    ▼
AppState.initWorkflowEngine()
    │
    ▼
RunPhaseCmd(PhaseInitialize)  →  engine.RunPhase() in goroutine
    │
    ▼
PhaseResultMsg arrives via Bubble Tea message
    │
    ▼
AppState transitions to next phase
    │
    ▼
RunPhaseCmd(PhaseDiscuss) → ... → RunPhaseCmd(PhaseShip)
```

Messages from the engine reach the TUI through a `channelEmitter` that writes to a buffered channel, drained by `drainEmitterCmd()`.
