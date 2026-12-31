---
name: "NANO MOMO — Fresh Emerald & Cream"
description: "An editorial, Instagram-inspired mobile social and loyalty design system pairing deep emerald green with warm crisp whites and high-contrast serif-sans typography."
---

## Overview

NANO MOMO blends the tactile warmth of a neighborhood momo rewards card with the clean, effortless rhythm of a modern social app. Designed mobile-first for Android, the interface pairs deep forest-emerald surfaces and subtle concentric ring textures with generous white and soft sage-cream canvases. The mood is fresh, friendly, and unhurried—never cluttered like a generic delivery marketplace.

## Colors

The palette is anchored in NANO MOMO's signature emerald green (`#12613B`), paired with crisp white cards, soft sage-tinted surfaces (`#F7FAF4`), and high-contrast forest ink (`#181D19`). Warm apricot (`#FAD4B8`) appears exclusively as the mascot badge backdrop, while semantic status colors (`success`, `warning`, `error`) are reserved for live stamp updates, referral payouts, and validation states.

```yaml
colors:
  mascot-badge: "#FAD4B8"
  brand-emerald: "#12613B"
  brand-forest: "#0A4629"
  success: "#1B7A43"
  warning: "#B45309"
  light:
    primary: "#004828"
    on-primary: "#FFFFFF"
    primary-container: "#12613B"
    on-primary-container: "#FFFFFF"
    secondary: "#496552"
    on-secondary: "#FFFFFF"
    secondary-container: "#CBEAD2"
    on-secondary-container: "#1C3626"
    tertiary: "#6A282D"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFDADA"
    on-tertiary-container: "#591A21"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F7FAF4"
    on-background: "#181D19"
    surface: "#F7FAF4"
    surface-dim: "#D8DBD5"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F5EF"
    surface-container: "#ECEFE9"
    surface-container-high: "#E6E9E3"
    surface-container-highest: "#E0E3DE"
    on-surface: "#181D19"
    surface-variant: "#DBE5DB"
    on-surface-variant: "#404942"
    outline: "#707A71"
    outline-variant: "#BFC9BF"
    inverse-surface: "#2D312E"
    inverse-on-surface: "#EEF2EC"
    inverse-primary: "#8CD6A7"
  dark:
    primary: "#8CD6A7"
    on-primary: "#00391F"
    primary-container: "#12613B"
    on-primary-container: "#FFFFFF"
    secondary: "#B0CEB7"
    on-secondary: "#1C3626"
    secondary-container: "#324D3B"
    on-secondary-container: "#CBEAD2"
    tertiary: "#FFB3B5"
    on-tertiary: "#591A21"
    tertiary-container: "#873E43"
    on-tertiary-container: "#FFDADA"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#101411"
    on-background: "#E0E3DE"
    surface: "#101411"
    surface-dim: "#101411"
    surface-bright: "#363A36"
    surface-container-lowest: "#0B0F0C"
    surface-container-low: "#181D19"
    surface-container: "#1C211D"
    surface-container-high: "#272B27"
    surface-container-highest: "#323632"
    on-surface: "#E0E3DE"
    surface-variant: "#404942"
    on-surface-variant: "#BFC9BF"
    outline: "#89938A"
    outline-variant: "#404942"
    inverse-surface: "#E0E3DE"
    inverse-on-surface: "#2D312E"
    inverse-primary: "#206B44"
```

## Typography

**Crimson Pro** brings editorial warmth to hero headlines, loyalty card taglines, and welcome greetings, echoing the printed stamp card aesthetic. **Commissioner** handles all UI navigation, social captions, and dashboard metrics with crisp Android legibility. **Spline Sans Mono** renders stamp counts, referral codes, QR IDs, and ₹ currency figures with `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Crimson Pro"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Crimson Pro"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Crimson Pro"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Crimson Pro"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.1px
  title-lg:
    fontFamily: "Commissioner"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Commissioner"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 19px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.3px
```

## Layout & Spacing

Mobile-first Android layout targeting a 390px viewport with 16px horizontal page margins and a strict 4px/8px spacing rhythm. Content stacks vertically in single-column flows or clean 2-column metric grids, anchored by a sticky top header and a fixed 6-tab bottom navigation bar (`Home`, `Explore`, `Reels`, `Rewards`, `Messages`, `Profile`) on primary destinations.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 28px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy relies on tonal surface stepping (`surface` → `surface-container-lowest` white cards with subtle 1px `outline-variant` hairlines) rather than heavy drop shadows. Only the signature emerald loyalty card and floating navigation/action sheets carry soft, diffused ambient shadows.

## Shapes

Generous, Apple-inspired continuous rounding defines every surface: full pills (`9999px`) for primary buttons, story rings, and stamp slots; `24px` (`xl`) for hero loyalty cards and auth sheets; and `16px` (`lg`) for feed cards, metric tiles, and message bubbles.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 14px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel light and tactile. Button presses and like/stamp taps respond in `120ms` with a subtle scale (`scale-95`), while cards and bottom sheets enter smoothly over `240ms` with an ease-out deceleration curve. Only `transform`, `opacity`, and color properties animate.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Warm, local, and inviting—like a favorite neighborhood spot in Jorhat, Assam. Use sentence case for headings, buttons, and navigation labels, and keep microcopy concise (`Buy 6 full plates · Get the 7th free`). Action labels name the concrete outcome (`Scan Customer QR`, `Redeem Free Plate`, `Copy Referral Link`, `Add Stamp`). Currency is formatted in Indian Rupees (`₹1,240`) with tabular numerals.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
