---
name: redesign-existing-projects
description: "Use when the user asks to redesign or improve an existing UI project. Audits the current codebase first across layout, typography, color, motion, responsiveness, and accessibility, then ships targeted improvements without rebuilding from scratch."
version: 1.0.0
author: gvnnya
license: MIT
metadata:
  hermes:
    tags: [redesign, audit, refactor, ui, taste]
    related_skills: [design-taste-frontend, minimalist-ui, industrial-brutalist-ui]
---

# Redesign Skill: Audit-First UI Improvements

> **Do not rebuild from scratch.** Refactor in place. Preserve brand assets. Improve what exists.

---

## 0. PRE-FLIGHT

Before touching any code:

1. **Get the codebase.** Use `read_file`, `search_files`, or `terminal` to inspect the project structure.
2. **Identify the framework.** React, Vue, Astro, plain HTML? Match it, don't change it.
3. **Set the dials** from the main taste skill:
   - `DESIGN_VARIANCE: +1` (slightly more experimental than current)
   - `MOTION_INTENSITY: +1` (add subtle motion over static)
   - `VISUAL_DENSITY: match existing`
4. **State your audit findings** before proposing changes.

---

## 1. AUDIT LENSES

### 1.A Layout
- Is there a consistent grid? (CSS Grid? Flex? Bootstrap?)
- Is spacing coherent? (Are padding/margin values arbitrary or following a scale?)
- Is the hierarchy clear? (Which element should the eye hit first?)
- Is the page centered? (Centered is safe but often boring at VARIANCE < 5)

### 1.B Typography
- How many typefaces? (Target: 2 max)
- Is there a clear size hierarchy? (H1 → H2 → H3 → body → small?)
- Line length on body text? (Target: 65-75ch)
- Are font sizes fluid or fixed?

### 1.C Color
- Palette size? (Target: neutral base + 1-2 accents max)
- Contrast passes WCAG AA? (Minimum 4.5:1 body, 3:1 large text)
- Dark mode? (If the project is light-only and the user didn't ask for dark mode — skip; if they did, build it properly)
- Any inaccessible color combinations?

### 1.D Motion
- Any animation at all? (If none, MOTION becomes 3-4 minimum)
- Are animations purposeful? (Does the spinner spin forever on first paint?)
- `prefers-reduced-motion` respected?

### 1.E Responsive
- Does it work below 768px? Below 400px?
- Are images sized properly (no CLS)?
- Touch targets ≥ 44x44px?

### 1.F Accessibility
- Semantic HTML?
- Focus indicators?
- Alt text on images?
- Form labels?
- Color-only differentiators?

---

## 2. PRIORITIZE CHANGES

**P0 (ship now):**
- Accessibility violations
- Broken responsive layouts
- Placeholder / Lorem ipsum content
- Missing meta tags / SEO

**P1 (ship this sprint):**
- Typography hierarchy
- Spacing consistency
- Color contrast improvements
- Motion additions (MOTION ≥ 4)

**P2 (nice to have):**
- Layout refinements
- Additional animations
- Design system alignment

---

## 3. DELIVERABLE FORMAT

For each change in the PR, state:

```
## Change: <what you changed>

### Before
<description of original state>

### After
<description of improvement>

### Why
<link to design principle, Section 9 accessibility rule, etc.>
```

---

## 4. VERIFICATION

- [ ] Audit complete — all 6 lenses reviewed
- [ ] Changes prioritized (P0 → P1 → P2)
- [ ] Brand assets preserved
- [ ] Framework unchanged
- [ ] Works at all breakpoints
- [ ] No new a11y regressions
- [ ] User shown before/after for key changes
