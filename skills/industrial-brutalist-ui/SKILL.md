---
name: industrial-brutalist-ui
description: "Use when the desired aesthetic is hard, mechanical, experimental — Swiss typography, sharp contrast, raw layout, unconventionally bold. Awwwards / agency vibe with no soft edges."
version: 1.0.0
author: gvnnya
license: MIT
metadata:
  hermes:
    tags: [brutalist, industrial, experimental, swiss, agency]
    related_skills: [design-taste-frontend, minimalist-ui]
---

# Industrial Brutalist UI Skill

> Hard mechanical language. Swiss type, sharp contrast, experimental layout. Not for B2B dashboards or public-sector sites.

---

## Dials (Override from base taste skill)

Set these before generating:

- **DESIGN_VARIANCE: 9** — asymmetrical, broken grid, intentional chaos
- **MOTION_INTENSITY: 8** — scroll-triggered, magnetic, kinetic type
- **VISUAL_DENSITY: 3** — sparse but loud; every element must earn its space

---

## Layout

- **Asymmetric layouts** are the default. No centered columns.
- **Full-bleed hero** with overlapped or offset text.
- **Broken grid:** Elements overflow their containers intentionally.
- **Split sections:** 60/40 or 70/30 splits. Heavy asymmetry.
- **Diagonal cuts** on section dividers (via `clip-path`) are acceptable.
- **Overlapping text and images** — text floats over or under media.
- **No card shadows.** Shadows are for soft designs.
- **Hard borders** — `2px solid black` or `white`. No subtle borders.
- **Container queries** preferred over media queries for component-level responsiveness.

---

## Typography

- **1-2 typefaces.** Choose heavy, geometric, or grotesk.
- **Headings:** Cabinet Grotesk, Integral CF, migra, PP Neue Montreal, Space Grotesk (bold/extrabold).
- **Body:** Same as headings (light weight) or a neutral sans.
- **H1:** `font-size: clamp(3rem, 2rem + 5vw, 8rem)`. Bold to extrabold. Tight letter-spacing: `-0.03em` to `-0.05em`.
- **H2:** `font-size: clamp(2rem, 1.5rem + 3vw, 5rem)`.
- **H3:** `1.5rem-2rem`, weight 700+.
- **Body:** `1rem-1.125rem`, weight 400.
- **All caps** for labels, navigation, buttons. `letter-spacing: 0.05em`.
- **Line-height:** `0.9` for giant headings. `1.2-1.4` for body.
- **No max-width on headings** — let them break wide.
- **Text can be cut off by container edges** (intentional overflow).

---

## Color

- **High contrast:** Black + white as primary palette.
- **Accent:** 1 saturated color — electric blue, neon green, bright red, or yellow.
- **Inverted sections:** Alternate between black-on-white and white-on-black.
- **No gradients** (unless mono/duotone over images).
- **No muted tones.** Every color is at full saturation or not used.
- **Experimental:** Duotone images (cyan + magenta overlay, etc.).
- **Borders are `currentColor` with `2px` minimum.**

---

## Motion

- **Scroll-triggered reveals** with 40-80px offset, staggered.
- **Staggered entrance:** 60ms delay between items.
- **Hover:** Scale transforms (`transform: scale(1.02)`) and color shifts.
- **Magnetic cursor effects** on CTAs (GSAP or Framer Motion).
- **Marquee / ticker** text for decorative sections.
- **`prefers-reduced-motion`** still respected — fall back to `opacity` transitions.

---

## Components

- **Buttons:** Solid black or white. No border-radius (`border-radius: 0`). Caps text. Large padding: `16px 32px`.
- **Navigation:** Oversized links (2-3rem). Maybe vertical layout. Maybe diagonal.
- **Links:** Underline on hover only. Or no underline — instead a bold background color change.
- **Forms:** No rounded inputs (`border-radius: 0`). Heavy borders (`2px`). Focus ring is `2px solid currentColor`.
- **Loaders:** Spinner is a rotating geometric shape, not a generic circle.

---

## When NOT to use

- **Dashboards or data-heavy apps** (density dial would help, but brutalist layout hurts usability)
- **Public-sector, regulated, or accessibility-first sites** (contrast is fine but the layout chaos violates predictable navigation expectations)
- **E-commerce checkouts** (users need familiarity during payment)
- **SaaS landing pages for non-creative audiences** (CPO of an enterprise won't trust brutalist)

---

## Verification

- [ ] Layout is asymmetrical and intentional
- [ ] No subtle borders, shadows, or rounded corners
- [ ] High contrast: black/white base + 1 accent
- [ ] Typography is oversized and geometric
- [ ] Motion has personality (scroll reveals, staggered entrances)
- [ ] Responsive layout survives mobile (layouts collapse vertically but keep the attitude)
- [ ] Accessibility: contrast passes, focus indicators present, reduced motion respected
