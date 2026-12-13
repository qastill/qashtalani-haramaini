---
version: 1
name: qashtalani-haramaini-site
description: "Personal site of an energy-systems engineer. A warm charcoal canvas (#1b1a18) with one metallic-gold accent (#c9a84c), set entirely in Jost. Light weights for display type, uppercase tracked micro-labels for structure, hairline borders instead of heavy shadows, and a faint film grain over dark surfaces. A cream paper variant (#f6f5f1) carries the two advisory landing pages. The gold is used for emphasis and action only; it is never a decoration."
colors:
  accent: "#c9a84c"
  accent-hover: "#b8963f"
  accent-on-light: "#7a5c10"
  on-accent: "#111111"
  focus-ring: "#e6c76a"
  surface-hero: "#1b1a18"
  surface-section: "#22211e"
  surface-about: "#2d2b27"
  surface-card: "#2a2825"
  surface-deep: "#0f0e0d"
  surface-light: "#efece5"
  surface-paper: "#f6f5f1"
  text-primary: "#ffffff"
  text-secondary: "rgba(255,255,255,.78)"
  text-muted: "rgba(255,255,255,.6)"
  text-on-light: "#181818"
  hairline: "rgba(255,255,255,.13)"
typography:
  family: "Jost, sans-serif"
  display: { size: "clamp(3rem, 7.4vw, 6rem)", weight: 200, lineHeight: 0.96, tracking: "-0.02em" }
  section-title: { size: "clamp(2.1rem, 4.6vw, 3.5rem)", weight: 300, lineHeight: 1.02, tracking: "-0.01em", emphasis-weight: 600 }
  lead: { size: "clamp(1.5rem, 3vw, 2.15rem)", weight: 500, lineHeight: 1.25 }
  body: { size: "1.02rem", weight: 300, lineHeight: "1.6 to 1.85" }
  label: { size: "0.68rem", weight: 600, transform: uppercase, tracking: "0.14em to 0.16em" }
  minimum-size: "0.68rem"
rounded:
  inner: "8px"
  control: "10px"
  card: "14px to 20px"
  pill: "30px to 40px"
spacing:
  container: "1200px"
  gutter: "44px"
  section-y: "80px to 96px"
  nav-height: "66px"
  measure: "68ch"
components:
  button-primary: { background: "{colors.accent}", text: "{colors.on-accent}", radius: "{rounded.pill}", press: "translateY(1px)" }
  button-ghost: { border: "{colors.hairline}", text: "{colors.text-primary}", radius: "{rounded.pill}" }
  card: { background: "{colors.surface-card}", border: "1px solid {colors.hairline}", hover-lift: "-3px" }
  icon-tile: { background: "rgba(201,168,76,.1)", border: "1px solid rgba(201,168,76,.3)", icon: "{colors.accent}" }
  nav-link-current: { text: "{colors.text-primary}", underline: "1px {colors.accent}" }
---

# Design system

This file documents the design system of this site so that any person or coding
agent who edits a page keeps the same look. It is written for this site; it is not
copied from another brand. The tokens above are the source of truth and they match
the `:root` variables in `index.html`.

## Overview

The site presents one person: an engineer who works on electricity distribution,
energy transition and applied AI. The look must say "senior, technical, calm".
Three decisions carry that:

1. **One warm neutral family.** Every dark surface is a charcoal with a slight
   brown tint. There are no cool grays.
2. **One accent.** Metallic gold marks emphasis, the current state and the primary
   action. Nothing else on the page competes with it.
3. **Type does the layout work.** Jost at light weights for large text, small
   uppercase labels for structure, hairlines for separation.

## Colors

### Accent

- `#c9a84c` gold: emphasis words in titles, links in body text, primary buttons,
  icons, the current navigation link.
- `#b8963f`: hover state of gold surfaces.
- `#7a5c10`: the gold for light surfaces. `#c9a84c` on cream fails contrast, so
  light sections use this darker tone for text.
- `#e6c76a`: keyboard focus ring on dark surfaces.

### Surfaces (dark)

| Token | Value | Where |
|---|---|---|
| surface-hero | `#1b1a18` | Hero, page background |
| surface-section | `#22211e` | Experience, expertise, FAQ |
| surface-about | `#2d2b27` | "Who I am" section |
| surface-card | `#2a2825` | Cards on dark sections |
| surface-deep | `#0f0e0d` | Contact, footer |

Adjacent sections differ by one step of the same hue. Do not put a mid-gray or a
blue-gray section between them.

### Surfaces (light)

- `#efece5`: light sections inside the main page (organisations, publications).
- `#f6f5f1`: paper background of `energy-expert.html` and `ahli-energi.html`.

### Text

- Primary: `#ffffff`. Secondary: white at 78%. Muted: white at 60%.
- On light: `#181818`.

### Measured contrast (WCAG 2.1)

| Pair | Ratio |
|---|---|
| Gold on surface-hero | 7.61 |
| Gold on surface-about | 6.18 |
| Muted text on surface-about (worst case) | 6.09 |
| `#111` on gold button | 8.26 |
| `#7a5c10` on surface-light | 5.29 |

All text pairs must stay at 4.5 or more. Check a new pair before you use it.

### Exception: publisher colours

The publications panel colours each paper by its publisher (IEEE blue, Elsevier
orange, and so on). These colours carry information, so they stay. They are the
only place where a colour other than gold is allowed.

## Typography

One family, Jost, loaded from Google Fonts in weights 200 to 700.

- **Display** (hero name): weight 200, very large, tight line height. The surname
  is set in weight 600 for contrast.
- **Section titles**: weight 300 with the key words in weight 600 and gold.
- **Body**: weight 300, line height 1.6 to 1.85, at most 68 characters per line.
- **Labels**: 0.68rem, uppercase, weight 600, tracking 0.14em to 0.16em.

Rules:

- No text is smaller than 0.68rem (about 11px).
- Tracking above 0.16em is not used; wide tracking on small text hurts reading.
- Headings use `text-wrap: balance`. Paragraphs use `text-wrap: pretty`.
- Figures in metrics use `font-variant-numeric: tabular-nums`.

## Layout

- Container: 1200px maximum, 44px side padding, less on phones.
- Sections: 80px to 96px vertical padding.
- Navigation: sticky, 66px high, translucent charcoal with blur.
- The hero uses `min-height: 100dvh` with a `100vh` fallback.

## Elevation and depth

- Separation comes from hairline borders (`rgba(255,255,255,.13)`) and a one-step
  change of surface. Shadows are rare and soft.
- Cards lift 3px on hover. Larger lifts look like a template.
- A fixed film-grain overlay (opacity 0.045, `pointer-events: none`) sits over
  dark pages to remove the flat digital look. It is hidden in print.

## Shapes

- Pills (30px to 40px) for buttons and tabs.
- 14px to 20px for cards and media.
- 8px to 10px for small tiles and inputs.
- Icon tiles are gold-tinted squares with a gold hairline and a gold line icon.
  Icons use one stroke style. No gradient fills, no gloss.

## Components

### Buttons

- Primary: gold pill, `#111` uppercase label, arrow in a dark circle.
- Ghost: transparent pill with a hairline border.
- Every button has hover, `:active` (moves down 1px) and `:focus-visible` states.

### Navigation

- Links are uppercase labels in secondary text colour.
- The link of the section in view becomes white with a 1px gold underline. The
  script sets `aria-current="true"` on it.
- A "Skip to content" link is the first focusable element on the main page.

### Cards

- Dark card on a dark section: `surface-card`, hairline border, 3px hover lift.
- A card never has both a heavy shadow and a border.

### Tabs

- Inactive: hairline pill. Active: gold pill with dark text and a dark icon.

## Do's and don'ts

### Do

- Use gold for one job per view: the emphasis word, the action, or the state.
- Keep all neutrals in the warm family.
- Keep body lines at 68 characters or fewer.
- Give each interactive element hover, active and focus states.
- Respect `prefers-reduced-motion`: reveal animations and smooth scroll turn off.

### Don't

- Don't add a second accent colour or a multi-colour icon set.
- Don't use purple or blue gradients, glossy tiles or glow shadows.
- Don't set text below 0.68rem or at less than 60% white on dark.
- Don't put gold text on a mid-gray or on cream; use `#7a5c10` on light surfaces.
- Don't animate `top`, `left`, `width` or `height`; use `transform` and `opacity`.

## Responsive behaviour

- At 1120px and below, the navigation links move into the menu button.
- At 390px wide, no page scrolls horizontally. Check this after each layout change.
- Grids fall to one column on phones.

## Pages

| Page | Theme | Notes |
|---|---|---|
| `index.html` | Dark | Full system, all components |
| `expertise.html`, `interest.html` | Dark | Same tokens, no skip link |
| `energy-expert.html`, `ahli-energi.html` | Paper | Light variant, olive focus ring |
| `insights.html` | Dark | Private analytics view, own tokens, not restyled |
| `index-classic.html` | Legacy | Earlier design, kept as it was |

## How to check a change

1. Serve the folder (`python3 -m http.server`) and open the page at 1440px and
   at 390px.
2. Confirm there is no horizontal scroll and no console error.
3. Press Tab from the top of the page: the skip link shows first, and each focus
   ring is visible.
4. Turn on "reduce motion" in the system settings and reload: all content shows
   without animation.
