---
name: Aether Sudoku
colors:
  surface: '#0f131c'
  surface-dim: '#0f131c'
  surface-bright: '#353942'
  surface-container-lowest: '#0a0e16'
  surface-container-low: '#181c24'
  surface-container: '#1c2028'
  surface-container-high: '#262a33'
  surface-container-highest: '#31353e'
  on-surface: '#dfe2ee'
  on-surface-variant: '#c7c4d7'
  inverse-surface: '#dfe2ee'
  inverse-on-surface: '#2c3039'
  outline: '#908fa0'
  outline-variant: '#464554'
  surface-tint: '#c0c1ff'
  primary: '#c0c1ff'
  on-primary: '#1000a9'
  primary-container: '#8083ff'
  on-primary-container: '#0d0096'
  inverse-primary: '#494bd6'
  secondary: '#7bd0ff'
  on-secondary: '#00354a'
  secondary-container: '#00a6e0'
  on-secondary-container: '#00374d'
  tertiary: '#4edea3'
  on-tertiary: '#003824'
  tertiary-container: '#00885d'
  on-tertiary-container: '#000703'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#c4e7ff'
  secondary-fixed-dim: '#7bd0ff'
  on-secondary-fixed: '#001e2c'
  on-secondary-fixed-variant: '#004c69'
  tertiary-fixed: '#6ffbbe'
  tertiary-fixed-dim: '#4edea3'
  on-tertiary-fixed: '#002113'
  on-tertiary-fixed-variant: '#005236'
  background: '#0f131c'
  on-background: '#dfe2ee'
  surface-variant: '#31353e'
typography:
  display-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 30px
    fontWeight: '600'
    lineHeight: 38px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0em
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0em
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 18px
    letterSpacing: 0.01em
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  grid-numeral-lg:
    fontFamily: JetBrains Mono
    fontSize: 28px
    fontWeight: '500'
    lineHeight: 32px
    letterSpacing: 0em
  grid-numeral-md:
    fontFamily: JetBrains Mono
    fontSize: 22px
    fontWeight: '500'
    lineHeight: 26px
    letterSpacing: 0em
  grid-pencil:
    fontFamily: JetBrains Mono
    fontSize: 10px
    fontWeight: '400'
    lineHeight: 10px
    letterSpacing: 0em
  timer-display:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 0.75rem
  gutter-desktop: 1.5rem
  margin: 1rem
  margin-tablet: 2rem
  margin-desktop: 3rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 0.75rem
  space-lg: 1.25rem
  space-xl: 2rem
---

## Brand & Style

This design system expresses a focused, distraction-free environment for pure logical contemplation. It merges technical precision with the luxurious tactile feel of high-end consumer hardware. The target audience encompasses analytical thinkers, daily logic-puzzle enthusiasts, and aesthetic-conscious mobile users who value fluid micro-interactions and typographic rigor over cluttered gamification.

The visual style blends **Technical Minimalism** with **Deep Tonal Layering**:
- **Atmosphere:** Absolute void surfaces optimized for OLED efficiency, punctuated by deep cold-slate modules.
- **Cognitive Clarity:** High visual quietude. Interfaces step back completely during gameplay, bringing mathematical relations to the forefront.
- **Tactile Response:** Interactions feel dampened, weighted, and crisp, simulating precision micro-switches rather than arcade game physics.

## Colors

The palette relies on absolute darkness for focus, structured slate tones for hierarchy, and controlled luminous accents for state feedback.

### Surface System
- **Void Surface (`#0B0F17`):** Primary background layer for fullscreen views; conserves OLED power and minimizes eye strain.
- **Base Canvas (`#111827`):** Secondary container surface for game-board enclosures, sheets, and modal viewports.
- **Elevated Slate (`#1F2937`):** Active card states, cell default backgrounds, keypads, and utility toolbars.
- **Interactive Highlight (`#374151`):** Hover, press, and focused states for keypad buttons and navigation targets.
- **Structural Stroke (`#2D3748`):** 1px structural boundaries isolating grid sub-quadrants and input fields without visual noise.

### Accent & Semantic Accents
- **Primary Indigo (`#6366F1`):** Main interactive brand driver, primary action triggers, and global highlight states.
- **Secondary Cyan (`#38BDF8`):** Active cell selector, peer cell highlighting, and numerical crosshair paths.
- **Validation Emerald (`#10B981`):** Solved board states, correct conflict-free completions, and progress indicators.
- **Error Coral (`#F43F5E`):** Rule violations, mismatched row/column/quadrant conflicts, and remaining-life warnings.

## Typography

The typographic hierarchy utilizes a deliberate dual-font architecture:
- **UI & Structural Narrative:** `Plus Jakarta Sans` delivers approachable, modern clarity for titles, navigation, and settings.
- **Mathematical Data & Cells:** `JetBrains Mono` governs board numbers, pencil marks, timers, and stat summaries, ensuring uniform glyph bounds and strict tabular alignment.

### Typographic Hierarchy Rules
- Given values placed by puzzle generation render in `grid-numeral-*` using `#FFFFFF` at weight `600`.
- User-placed entries render in `#38BDF8` or `#6366F1` at weight `500` to maintain immediate provenance differentiation.
- Pencil candidate marks occupy a rigid 3×3 internal grid within each cell, set in `grid-pencil` at opacity `60%` using `#9CA3AF`.
- Timers, error tallies, and move counters strictly adopt `timer-display` to eliminate proportional width jitter during play.

## Layout & Spacing

Layout rhythm follows a strict 4px/8px incremental scale tailored for edge-to-edge mobile portrait balance and responsive centered desktop bounds.

### Canvas Adaptation
- **Mobile (<640px):** Single-column layout. The Sudoku board expands to `calc(100vw - 2rem)` with a strict 1:1 aspect ratio constraint. Action bars sit pinned to bottom safe areas.
- **Tablet (640px–1024px):** Centered game canvas capped at 540px. Input controls anchor dynamically below the board with expanded `space-lg` touch padding.
- **Desktop (>1024px):** Two-column structural composition within a max-width 960px container: 9×9 grid anchored on the left (540px square), telemetry, solver controls, and notes panel placed on the right.

### Board Spacing Mechanics
- Internal cell gap: `1px` subtle divider lines.
- 3×3 block boundaries: `2px` accented stroke dividers.
- Keypad grid: 9 uniform numerical slots with horizontal spacing locked to `space-sm` for reliable thumb ergonomics.

## Elevation & Depth

Visual hierarchy uses tonal surface stacking paired with low-contrast borders instead of diffuse shadows, maintaining an authentic OLED aesthetic.

### Layer Stack
- **Floor 0 (Background):** Deep OLED Black (`#0B0F17`). Uninterrupted matte base.
- **Floor 1 (Board & Containers):** Base Canvas (`#111827`) bordered by a continuous 1px stroke of `#2D3748`.
- **Floor 2 (Interactive Modules):** Keypad pads, tool icons, and stats badges hover at Elevated Slate (`#1F2937`).
- **Floor 3 (Focused & Active Selection):** Electric Cyan tint overlays (`rgba(56, 189, 248, 0.12)`) bounded by active inset borders (`#38BDF8`).

### Highlight Overlays
Selected rows, columns, and 3×3 boxes employ soft geometric washes:
- **Axis Guide Wash:** `rgba(255, 255, 255, 0.03)` across active row and column headers.
- **Matching Value Highlights:** `rgba(99, 102, 241, 0.15)` across all instances of the currently highlighted numeral.
- **Error Conflicts:** `rgba(244, 63, 94, 0.18)` fill with `#F43F5E` numeral color.

## Shapes

The geometry balances structural grid rigidity with organic external silhouettes:
- **Outer Frames & Modal Sheets:** Utilize `rounded-xl` (1.5rem) to echo mobile hardware chassis curves.
- **Keypad & Action Buttons:** Styled with `rounded-lg` (1rem) for an ergonomic, tactile touch target.
- **Internal Sudoku Cells:** Softened minimally with `rounded` (0.25rem) to preserve internal square density while preventing abrasive interior junctions.
- **Status Pills & Chips:** Styled with total-radius curves (pill) for contrast against the square 9×9 puzzle grid.

## Components

### Sudoku Cell
- **Base State:** Surface `#111827`, border `#2D3748`, numeral `#F9FAFB`.
- **Selected State:** Background `rgba(56, 189, 248, 0.15)`, 1.5px continuous outline in `#38BDF8`.
- **Peer State (Same row/column/box):** Background `rgba(255, 255, 255, 0.02)`.
- **Identical Number State:** Background `rgba(99, 102, 241, 0.22)`, numeral font weight `600`.
- **Error State:** Background `rgba(244, 63, 94, 0.15)`, numeral `#F43F5E` with micro horizontal shake transition (200ms).
- **Pencil Mark Grid:** Uniform 3×3 mini-grid within cell. Font size `10px`, color `#9CA3AF`.

### Keypad Buttons (1–9 Input)
- **Geometry:** Height 56px, flexible width, `rounded-lg`.
- **Surface:** Fill `#1F2937`, border 1px `#2D3748`.
- **Typography:** `JetBrains Mono` 20px, weight `500`, color `#FFFFFF`.
- **Active / Pressed State:** Scale transform `0.96`, background `#374151`, transition `80ms cubic-bezier(0.2, 0.8, 0.2, 1)`.
- **Completed Digit State:** Opacity `30%`, pointer events disabled once 9 instances are accurately placed on board.

### Buttons (Primary & Secondary)
- **Primary:** Gradient/Solid `#6366F1`, text `#FFFFFF`, label font weight `600`, subtle inset top glow `rgba(255, 255, 255, 0.15)`.
- **Secondary (Icon / Utility):** Surface `#1F2937`, border 1px `#2D3748`, color `#9CA3AF`, active state `#FFFFFF`. Used for Undo, Erase, Notes, and Hint buttons.

### Chips & Stat Badges
- Pill-shaped container (`rounded-full`), padding `4px 12px`.
- Border 1px `#2D3748`, background `rgba(31, 41, 55, 0.6)`.
- Integrates `JetBrains Mono` label for metrics (e.g., "TIME 02:45", "MISTAKES 1/3").

### Input Fields & Modal Settings Cards
- Minimalist background `#1F2937`, 1px border `#2D3748`, active focus ring in `#6366F1`.
- Clean divider lines separating rows inside settings cards, eliminating inner margins for an authentic iOS/OLED settings list feel.

### Selection Controls (Checkboxes & Radios)
- Rounded-md for checkboxes (0.25rem), circular for radios.
- Unchecked: 1.5px border `#374151`, background transparent.
- Checked: Background `#6366F1`, border `#6366F1`, inner icon `#FFFFFF`.