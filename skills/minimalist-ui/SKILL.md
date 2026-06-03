---
name: minimalist-ui
description: "Use when the desired aesthetic is clean, restrained, editorial — Notion, Linear, or Apple-style. Low variance, high whitespace, restrained motion, neutral palette with a single accent."
version: 1.0.0
author: gvnnya
license: MIT
metadata:
  hermes:
    tags: [minimalist, ui, clean, editorial, linear-style]
    related_skills: [design-taste-frontend, industrial-brutalist-ui]
---

# Minimalist UI Skill

> Notion / Linear / Apple aesthetic. Restrained palette, crisp structure, generous whitespace.

---

## Dials (Override from base taste skill)

Set these before generating:

- **DESIGN_VARIANCE: 5** — symmetrical layout, single-column or two-column max
- **MOTION_INTENSITY: 3** — only hover transitions, no entrance animations
- **VISUAL_DENSITY: 2** — generous padding, lots of whitespace

---

## Layout

- **Single-column** layouts preferred. Two-column only when comparing content (pricing, features).
- **Centered hero.** Headline + subtext + CTA. No asymmetry.
- **Contained widths:** `max-width: 720px` for text content, `max-width: 1100px` for full sections.
- **Section padding:** 80-120px top, 64-80px bottom.
- **Card padding:** 32px minimum.
- **No overlapping elements.** No floating or absolute-positioned decoration.
- **Borders:** `1px solid hsl(var(--border))` with a very subtle stroke (`hsl(0 0% 85%)` light, `hsl(0 0% 20%)` dark).

---

## Typography

- **1 typeface.** Use Inter, Satoshi, or Geist.
- **Weights:** 300-500 only. Never bold or black weights.
- **H1:** `font-size: clamp(2rem, 1.5rem + 2vw, 3.5rem)`, weight 500.
- **H2:** `font-size: clamp(1.5rem, 1.25rem + 1vw, 2rem)`, weight 400.
- **H3:** `1.25rem`, weight 500.
- **Body:** `1rem` / `1.125rem`, weight 400, line-height 1.6.
- **Small:** `0.875rem`, color muted.
- **Letter-spacing:** `-0.02em` on H1, `0` on everything else.
- **Max line length:** 65ch.

---

## Color

- **Neutral palette:** slate or zinc scale.
- **Background:** white (light) / near-black (`#0a0a0a`, not `#000`) (dark).
- **Surface:** `hsl(0 0% 96%)` (light card) / `hsl(0 0% 12%)` (dark card).
- **Text:** `hsl(0 0% 10%)` / `hsl(0 0% 90%)`.
- **Muted text:** `hsl(0 0% 50%)`.
- **Accent:** 1 color only. Blue (`hsl(220 70% 50%)`) or the brand color.
- **No gradients. No multiple accents. No decorative color.**
- **Focus ring:** Accent color with `box-shadow`.

---

## Motion

- **Hover transitions only:** 200ms ease-out on links, buttons, cards.
- **Properties:** `opacity`, `transform`, `background-color`, `box-shadow`.
- **No entrance animations.** No scroll reveals. No parallax.
- **Elevation on hover:** `box-shadow: 0 4px 12px hsl(0 0% 0% / 0.08)` (light) or `0 4px 12px hsl(0 0% 0% / 0.3)` (dark).

---

## Components

- **Buttons:** Pill or slightly rounded (`border-radius: 8px`). Filled for primary, ghost for secondary.
- **Cards:** White background, subtle border, 8px radius, 32px padding.
- **Navigation:** Simple top bar with logo left, links right. No mega menus.
- **Forms:** Clean inputs with border-bottom or minimal border. Floating labels optional.

---

## Verification

- [ ] Total typefaces: 1
- [ ] Accent colors: 1
- [ ] Section padding ≥ 80px
- [ ] No entrance animations
- [ ] Max line length ≤ 65ch
- [ ] Responsive at all breakpoints (320px+)
- [ ] Accessible (4.5:1 minimum contrast)
