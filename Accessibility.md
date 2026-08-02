# Accessibility

M31 Autonomous (M31A) provides terminal accessibility support through integrated UI components and design tokens. The standalone `a11y` package was removed in v1.7.1 during architecture cleanup; its features are now built into the theme system and reusable components.

## Current Accessibility Features

### Visible Focus Indicators

**Source:** [`internal/ui/tui/components/cursor_indicator.go`](https://github.com/eshanized/M31A/blob/master/internal/ui/tui/components/cursor_indicator.go)

`RenderFocusRing()` wraps interactive elements in a visible focus ring border using the theme's `BorderFocus` color when focused. This provides clear visual feedback for keyboard navigation.

### Keyboard-Accessible Empty States

**Source:** [`internal/ui/tui/components/empty_state.go`](https://github.com/eshanized/M31A/blob/master/internal/ui/tui/components/empty_state.go)

Empty states support full keyboard navigation:
- `j/k` or `Up/Down` to navigate between actions
- `Enter` to activate the focused action
- `Esc` to close
- Focus indicator (`→` prefix) shows the currently selected action
- Keyboard hint text adapts based on whether actions are present

### ANSI SGR Fallbacks

**Source:** [`internal/ui/tui/theme/tokens.go`](https://github.com/eshanized/M31A/blob/master/internal/ui/tui/theme/tokens.go)

The theme system uses standard ANSI SGR escape sequences for colors and styles, ensuring compatibility across terminal emulators. The `BorderFocus` token (`#4A6CF7`) is used for focus rings and active states.

### Design Token Integration

**Source:** [`internal/ui/tui/theme/tokens_semantic.go`](https://github.com/eshanized/M31A/blob/master/internal/ui/tui/theme/tokens_semantic.go)

The `SemanticStyles` struct includes dedicated focus-related styles:
- `InputFocused` — focused text input
- `FocusRing` — focus ring border
- `FocusRingOff` — unfocused ring

These are built once per theme change and used consistently across all 33 screens and 40+ components.

### Reduced Motion Support

**Source:** [`internal/ui/tui/config_model.go`](https://github.com/eshanized/M31A/blob/master/internal/ui/tui/config_model.go)

The UI config includes `reduced_motion = false` setting (defaults to `false`). When enabled, animations and transitions are minimized.

### Text-Based Health Status

Health and status indicators use text labels (not just colors) for colorblind accessibility:
- Status badges include text: "Running", "Success", "Error", "Warning"
- Context meter shows percentage text alongside color coding

## Terminal Detection (Legacy)

The former `internal/tui/a11y/terminal.go` provided terminal emulator detection via:
- `TERM_PROGRAM` — iTerm2, WezTerm, Alacritty, Windows Terminal
- `TERM` — Kitty, tmux
- `SSH_CONNECTION` — SSH sessions
- `TMUX` — tmux sessions

This was removed as the features it gated (OSC 1337, semantic labels, regions) were iTerm2-specific and not widely portable. The current focus-ring and keyboard navigation approach works across all terminals.

## Integration Points

Accessibility features are integrated at the component level:

| Feature | Component/Token | Purpose |
|---------|----------------|---------|
| Focus ring | `cursor_indicator.RenderFocusRing()` | Visual focus indicator for any interactive element |
| Keyboard empty state | `EmptyState` | Navigable action lists with keyboard shortcuts |
| Focus styles | `tokens_semantic.go` — `FocusRing`, `InputFocused` | Consistent focus styling across screens |
| Reduced motion | `config.reduced_motion` | User preference for minimal animation |

## Usage Example

```go
// Adding focus ring to a custom component
import "github.com/eshanized/M31A/internal/ui/tui/components"

rendered := components.RenderFocusRing(content, isFocused, theme, width)

// Creating keyboard-navigable empty state
state := components.EmptyState{
    Title:    "No sessions found",
    Subtitle: "Start a new workflow to create one",
    Actions: []components.Action{
        {Label: "New Workflow", Hint: "ctrl+w", OnActivate: startNewWorkflow},
        {Label: "Browse History", Hint: "ctrl+h", OnActivate: browseHistory},
    },
    Theme:  theme,
    Width:  80,
    Height: 20,
}
rendered := state.Render()
```

## Configuration

| Setting | Config Key | Default | Description |
|---------|------------|---------|-------------|
| Reduced motion | `ui.reduced_motion` | `false` | Minimize animations |
| Theme | `ui.theme` | `"dark"` | Color theme (affects focus colors) |

See [Configuration](Configuration) for full config reference.
