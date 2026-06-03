# Taste Skill 🎨

**Anti-slop design taste for Hermes Agent.** Gives your AI premium frontend instincts — better layout, typography, motion, and spacing instead of generic AI-looking UIs.

Inspired by [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (30k ⭐), built **Hermes-native**.

## Skills

| Skill | Install | What it does |
|-------|---------|-------------|
| **design-taste-frontend** | `design-taste-frontend` | Anti-slop frontend: landing pages, portfolios, redesigns. Reads the brief, infers design direction, ships interfaces that don't look templated. |
| **redesign-existing-projects** | `redesign-existing-projects` | Audit an existing UI first, then fix layout, spacing, hierarchy, styling. |
| **minimalist-ui** | `minimalist-ui` | Editorial product UI (Notion/Linear vibes), restrained palette, crisp structure. |
| **industrial-brutalist-ui** | `industrial-brutalist-ui` | Hard mechanical language: Swiss type, sharp contrast, experimental layout. |

## Usage

Load a skill in your Hermes session:

```
/skill design-taste-frontend
```

Or preload on launch:

```bash
hermes -s taste-skill/design-taste-frontend
```

Once loaded, the skill's rules guide your Hermes in all frontend work.

## Design Dials

The core `design-taste-frontend` skill has three adjustable dials:

- **DESIGN_VARIANCE** (1-10) — Layout experimentation. 1 = centered/safe, 10 = asymmetric/artsy
- **MOTION_INTENSITY** (1-10) — Animation depth. 1 = static, 10 = cinematic
- **VISUAL_DENSITY** (1-10) — Information per viewport. 1 = airy, 10 = packed

Edit these at the top of `skills/design-taste-frontend/SKILL.md` to dial in your taste.

## Brand Palette

| Color | Hex | Role |
|-------|-----|------|
| ⬛ Black | `#000000` | Primary text, dark surfaces |
| 🟦 Blue | `#072AC8` | Accent, CTAs, links |
| ⬜ White | `#FFFFFF` | Background, light surfaces |

## Installation

```bash
git clone https://github.com/gvnnya/taste-skill.git
# Or install individual skills
hermes skills install https://raw.githubusercontent.com/gvnnya/taste-skill/main/skills/design-taste-frontend/SKILL.md --name design-taste-frontend
```

## License

MIT
