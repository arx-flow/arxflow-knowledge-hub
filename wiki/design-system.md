---
type: integration
title: "Design System"
tags: [design-system, ux, mobile, accessibility]
status: production
last_verified: 2026-04-10
---

# Design System

## Overview

ArxFlow's design system governs all visual decisions across the hat designer UI. It evolved from scattered feedback memories and three separate docs into a single consolidated reference (`apps/web/docs/design-system.md`) with an AI skill enforcer that auto-triggers on component edits.

## Architecture

### Semantic Token Layer

As of March 2026, all 43 component/page files migrated from 384 hardcoded Tailwind gray/white/black classes to semantic CSS custom properties (ARX-146). The entire app palette is now controlled by the `:root` block in `apps/web/src/app/globals.css`.

**Token mapping:**
| Hardcoded | Semantic | Role |
|-----------|----------|------|
| `bg-white` | `bg-card` or `bg-background` | Surface |
| `bg-gray-50/100` | `bg-secondary` | Recessed surface |
| `bg-gray-900/black` | `bg-primary` | Primary action |
| `text-gray-900/700` | `text-foreground` | Body text |
| `text-gray-600/500/400` | `text-muted-foreground` | Secondary text |
| `text-white` (on dark) | `text-primary-foreground` | Inverse text |
| `border-gray-*` | `border-border` | Dividers |

**Tuned zinc values:** background=0.96 (off-white), card=1.0 (white), secondary=0.94, border=0.87, muted-foreground=0.45. Dark mode was tested (2026-03-24) and rejected — Luke prefers light with visual depth over dark zinc.

**Embed exception**: The Shopify embed route used to have separate glassmorphism styling (`bg-white/30 backdrop-blur-md`). After the [[mobile-layout-evolution]] to full-screen overlay, embed styling was unified with standalone. All visual differences now flow through `LayoutConfig` tokens in `LayoutContext.tsx` (functional flags only: `showHeader`, `showWelcomeModal`, `showGuestBanner`, `readUrlParams`).

### Consolidated Documentation

`apps/web/docs/design-system.md` is the single source of truth. Eight sections: philosophy, layout architecture, motion/animation, visual language, component patterns, responsive design, accessibility, Tailwind conventions. Absorbs the three original docs (`mobile-responsive-design.md`, `accessibility.md`, `tailwind-best-practices.md`).

### Skill Enforcer

`.claude/skills/design-system/` (150 lines + 5 reference files) auto-triggers when editing component files. Encodes design taste rules so AI-generated UI avoids generic patterns.

**Reference files** (loaded on-demand via progressive disclosure):
- `spacing-density.md` — whitespace rhythm, preview panel breathing room
- `color-taste.md` — warm stone palette restraint, accent sparingness
- `typography-hierarchy.md` — 3-level max, weight discipline
- `composition.md` — flat over nested, one job per region
- `interaction-states.md` — hover/disabled/loading state completeness

Inspired by Neethan Wu's "Design Without Designing" article — encoding taste so AI doesn't produce generic shadcn.

## Constraints

- **No dark mode.** Tested and rejected. Improve the light palette instead.
- **Embed = standalone.** Never re-introduce embed-specific styling. Functional checks only.
- **Tokens only.** No new hardcoded Tailwind color classes. All colors through semantic tokens.
- **Single doc.** New design rules go in `design-system.md`, not separate files.

## History

1. **Pre-ARX-146**: Beige/white scheme with insufficient contrast. Material options blended together, panels indistinguishable. Background=card=white, secondary at 97% lightness, borders at 92.2%.
2. **ARX-146 migration** (March 2026): 384 colors -> semantic tokens. Zinc palette tuned for depth. Commit 856e293.
3. **Embed unification** (March 2026): Removed all glassmorphism, `useGlassmorphism` prop deleted, `body.embed-transparent` CSS rule removed. Extension CSS shifted from blue Shopify tints to neutral zinc.
4. **Doc consolidation** (April 2026): Three docs -> one. Skill expanded with taste rules and progressive disclosure references. Commit 18d3ab0.

## Sources

- ARX-146: Semantic token migration
- Embed styling unification project
- Design system doc consolidation project
- Design system skill expansion project
