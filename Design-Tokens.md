# Design Tokens

M31 Autonomous (M31A) uses a structured design system with pre-defined constants for colors, typography, spacing, elevation, and motion. Tokens ensure visual consistency across all 33 screens and 40+ components.

Source: [`internal/ui/tui/theme/tokens*.go`](https://github.com/eshanized/M31A/tree/master/internal/ui/tui/theme)

## Color Palette

**Source:** [`internal/ui/tui/theme/tokens.go`](https://github.com/eshanized/M31A/blob/master/internal/ui/tui/theme/tokens.go)

42 color constants organized by category:

### Backgrounds

| Token | Hex | Description |
|-------|-----|-------------|
| `BgBase` | `#0F1117` | Root background (dark graphite) |
| `BgSurface` | `#1A1D27` | Card/panel background |
| `BgSurfaceHigh` | `#242836` | Elevated surface |
| `BgSurfaceHighest` | `#2E3345` | Highest elevation surface |

### Borders

| Token | Hex | Description |
|-------|-----|-------------|
| `BorderDefault` | `#3A3F52` | Standard border |
| `BorderSubtle` | `#2A2E3D` | Subtle separator |
| `BorderFocus` | `#4A6CF7` | Focus ring |

### Text

| Token | Hex | Description |
|-------|-----|-------------|
| `TextPrimary` | `#E2E4E9` | Primary text (soft white) |
| `TextSecondary` | `#9CA3B4` | Secondary text |
| `TextMuted` | `#6B7280` | Muted/label text |
| `TextFaint` | `#4B5060` | Faint/placeholder text |

### Accent

| Token | Hex | Description |
|-------|-----|-------------|
| `AccentPrimary` | `#4A6CF7` | Primary brand color |
| `AccentSoft` | `#4A6CF720` | Soft accent background |

### Semantic

| Token | Hex | Description |
|-------|-----|-------------|
| `Thinking` | `#A78BFA` | Thinking/reasoning |
| `Success` | `#34D399` | Success states |
| `Error` | `#F87171` | Error states |
| `Warning` | `#FBBF24` | Warning states |

### Diff

| Token | Hex | Description |
|-------|-----|-------------|
| `DiffAdded` | `#34D399` | Added lines |
| `DiffRemoved` | `#F87171` | Removed lines |
| `DiffAddedBg` | `#34D39915` | Added line background |
| `DiffRemovedBg` | `#F8717115` | Removed line background |

## Spacing

**Source:** [`internal/ui/tui/theme/tokens_spacing.go`](https://github.com/eshanized/M31A/blob/master/internal/ui/tui/theme/tokens_spacing.go)

| Token | Value | Description |
|-------|-------|-------------|
| `Spacing0` | 0 | No space |
| `Spacing1` | 1 | Extra small |
| `Spacing2` | 2 | Small |
| `Spacing3` | 3 | Medium |
| `Spacing4` | 4 | Large |

### Padding Scale

| Token | Value | Description |
|-------|-------|-------------|
| `PadNone` | 0 | No padding |
| `PadTight` | 1 | Tight padding |
| `PadNormal` | 2 | Standard padding |
| `PadRelaxed` | 3 | Relaxed padding |
| `PadLoose` | 4 | Loose padding |

## Typography

**Source:** [`internal/ui/tui/theme/tokens_typography.go`](https://github.com/eshanized/M31A/blob/master/internal/ui/tui/theme/tokens_typography.go)

Pre-computed lipgloss styles for consistent text rendering:

| Style | Description |
|-------|-------------|
| `StyleHeading` | Section headings |
| `StyleSubheading` | Sub-section headings |
| `StyleBody` | Body text |
| `StyleCaption` | Caption/label text |
| `StyleFaint` | Faint/secondary text |
| `StyleCode` | Code/monospace text |
| `StyleBrand` | Brand-colored text |
| `StyleBrandBold` | Bold brand-colored text |
| `StyleSuccess` | Success-colored text |
| `StyleError` | Error-colored text |
| `StyleWarning` | Warning-colored text |
| `StyleThinking` | Thinking/reasoning text |

## Elevation

**Source:** [`internal/ui/tui/theme/tokens_elevation.go`](https://github.com/eshanized/M31A/blob/master/internal/ui/tui/theme/tokens_elevation.go)

| Level | Value | Use Case |
|-------|-------|----------|
| `ElevationNone` | 0 | Flat content |
| `ElevationLow` | 1 | Cards, panels |
| `ElevationMedium` | 2 | Modals, dialogs |
| `ElevationHighest` | 3 | Overlays, popovers |

## Motion

**Source:** [`internal/ui/tui/theme/tokens_motion.go`](https://github.com/eshanized/M31A/blob/master/internal/ui/tui/theme/tokens_motion.go)

Animation duration constants:

| Token | Duration | Use Case |
|-------|----------|----------|
| `MotionInstant` | 50ms | Immediate feedback |
| `MotionFast` | 100ms | Quick transitions |
| `MotionNormal` | 150ms | Standard transitions |
| `MotionSlow` | 300ms | Emphasized transitions |
| `MotionGentle` | 500ms | Deliberate transitions |

## Semantic Styles

**Source:** [`internal/ui/tui/theme/tokens_semantic.go`](https://github.com/eshanized/M31A/blob/master/internal/ui/tui/theme/tokens_semantic.go)

The `SemanticStyles` struct contains 170+ named lipgloss styles organized by component category. Built once per theme change with zero per-frame allocations.

### Categories

| Category | Styles | Description |
|----------|--------|-------------|
| Typography | 20 | Text styles for headings, body, code, etc. |
| Buttons | 4 | Primary, secondary, danger, ghost |
| Cards | 7 | Default, elevated, bordered, success, error, warning, info |
| Panels | 3 | Default, sidebar, modal |
| Dialogs | 3 | Default, confirmation, error |
| Badges | 8 | Default, success, error, warning, info, neutral, outline, subtle |
| Status | 4 | Success, error, warning, info |
| Input | 7 | Default, focus, error, disabled, placeholder, cursor, selection |
| Toolbar | 4 | Default, active, separator, button |
| Sidebar | 4 | Default, active, hover, section |
| Tabs | 2 | Default, active |
| Lists | 5 | Default, item, selected, hover, separator |
| Table | 3 | Header, row, selected |
| Progress | 5 | Bar, track, success, error, text |
| Spinner | 4 | Default, success, error, thinking |
| Thinking | 6 | Block, header, content, label, icon, separator |
| Streaming | 2 | Cursor, separator |
| Tool Output | 7 | Default, success, error, header, content, separator, badge |
| Permission | 15 | Modal, header, body, footer, allow, deny, always, question, icon, key hint, separator, success, error, timeout, backdrop |
| Toast/Notification | 9 | Default, success, error, warning, info, title, message, icon, close |
| Banners | 3 | Default, success, error |
| Headers/Footers | 10 | Brand, breadcrumb, model, provider, context, cost, hints, status, separator, spinner |
| Separators | 4 | Default, subtle, strong, dashed |
| Selection/Cursor | 3 | Selection, cursor, active |
| Focus | 2 | Ring, outline |
| Disabled | 2 | Text, background |
| Empty State | 5 | Container, icon, title, description, action |
| Diff | 4 | Added, removed, context, header |
| Code | 8 | Block, inline, keyword, string, number, comment, function, type |
| Markdown | 8 | Heading, body, link, bold, italic, code, blockquote, list |
| Scroll | 2 | Track, thumb |
| Overlay | 2 | Backdrop, content |

### Usage

```go
// Build styles once per theme change
styles := theme.BuildSemanticStyles(currentTheme)

// Use in components
rendered := styles.Buttons.Primary.Render("Submit")
rendered := styles.Cards.Default.Render(content)
rendered := styles.Badges.Success.Render("Passing")
```

## Theme Integration

Tokens are consumed by the theme system. Each theme can override token values:

1. `tokens.go` defines the default palette
2. Theme files (e.g., `theme_dark.go`) override specific tokens
3. `BuildSemanticStyles(t Theme)` creates the complete style library from a theme
4. Components use semantic styles instead of raw color values

This ensures:
- Consistent visual language across all screens
- Easy theme customization (override tokens, not individual styles)
- Zero per-frame allocations (styles built once)
