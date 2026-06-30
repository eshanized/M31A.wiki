# Accessibility

M31 Autonomous (M31A) provides terminal accessibility support via screen reader announcements and terminal emulator detection. Accessibility features are gated to terminals that support the required escape sequences.

Source: [`internal/tui/a11y/`](https://github.com/eshanized/M31A/tree/master/internal/tui/a11y)

## Terminal Detection

**Source:** [`internal/tui/a11y/terminal.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/a11y/terminal.go)

Singleton detection via environment variables:

| Env Variable | Detected Terminals |
|--------------|-------------------|
| `TERM_PROGRAM` | iTerm2, WezTerm, Alacritty, Windows Terminal |
| `TERM` | Kitty, tmux |
| `SSH_CONNECTION` | SSH sessions |
| `TMUX` | tmux sessions |

### Terminal Types

| Type | OSC 1337 | Semantic Labels | Regions |
|------|----------|-----------------|---------|
| `TermITerm2` | Yes | Yes | Yes |
| `TermKitty` | No | No | No |
| `TermWezTerm` | Yes | No | No |
| `TermAlacritty` | No | No | No |
| `TermWindowsTerminal` | No | No | No |
| `TermTMux` | No | No | No |
| `TermSSH` | No | No | No |
| `TermGeneric` | No | No | No |

### Feature Detection

| Function | Description |
|----------|-------------|
| `SupportsOSC1337()` | true for iTerm2 and WezTerm |
| `SupportsSemanticLabels()` | true only for iTerm2 |
| `SupportsRegions()` | true only for iTerm2 |

## Screen Reader Announcements

**Source:** [`internal/tui/a11y/announce.go`](https://github.com/eshanized/M31A/blob/master/internal/tui/a11y/announce.go)

Functions that emit iTerm2 OSC 1337 escape sequences for screen reader support:

| Function | OSC Sequence | Purpose |
|----------|-------------|---------|
| `Announce(text)` | `SetStatusMessage` | Status bar announcement for screen readers |
| `DescribeElement(label, role)` | `SetSemanticLabel` | Semantic description of a UI element |
| `RegionStart(name)` | `PushRegion` | Begin a named region for structured navigation |
| `RegionEnd(name)` | `PopRegion` | End a named region |

### Usage Example

```go
// Announce a status change
a11y.Announce("Build completed successfully")

// Describe a UI element
a11y.DescribeElement("Task list", "navigation")

// Mark a region
a11y.RegionStart("main-content")
// ... render content ...
a11y.RegionEnd("main-content")
```

### Safety

All a11y functions are no-ops when the detected terminal does not support the required escape sequences. This ensures:
- No garbage output on unsupported terminals
- No broken escape sequences in tmux/SSH
- Graceful degradation across all environments

## Integration Points

Accessibility announcements are emitted at these TUI events:

| Event | Announcement |
|-------|-------------|
| Screen transition | "Switched to [screen name]" |
| Build/test result | "Build passed" / "3 tests failed" |
| Permission prompt | "Permission required for [tool]" |
| Phase transition | "Entering [phase] phase" |
| Error | "Error: [description]" |
| Toast notification | Toast content |
