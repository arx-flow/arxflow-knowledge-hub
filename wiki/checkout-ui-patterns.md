---
type: pattern
title: "Checkout UI Patterns"
tags: [ux, order-pipeline, mobile, design-system, accessibility]
confidence: proven
---

# Checkout UI Patterns

Collection of hard-won UI rules for the ORDER/checkout phase, extracted from three design iterations (April 2026). Each rule has a specific failure it prevents.

## Purpose-Built Phase Layouts

**Rule:** Phases that aren't about configuring a hat (ORDER, EDIT, future review phases) break out of `ResizablePanelGroup` with a purpose-built layout: large showcase LEFT (`flex-1 min-w-0`, `bg-secondary/30 rounded-2xl`), compact controls RIGHT (`w-[420px] flex-shrink-0`), `gap-4` between, no resize handle.

**Why:** The generic ResizablePanelGroup with drag handle communicates "configure." The ORDER phase tried reusing it, and the empty gallery panel felt "cheap, not well thought out." Breaking out produced a "CLEAN CLEAN oh my gosh" reaction. See [[order-page-redesign]].

**How to apply:** In `HatAppCore.tsx`, add conditional branches before the `ResizablePanelGroup` default. Desktop only (`&& showInlineWizardPanel`); mobile stacked layout stays unchanged. The showcase component composes `ImageDisplay` (gets `LoadingTimeline`, `GenerationFeedback`, `ImageActionsBar` for free). The right panel reuses `wizardPanel` which already has the card wrapper.

Candidate phases: ORDER (done), EDIT (done via `EditShowcase`), any future confirm/review phase.

## Design Density in Constrained Panels

**Rule:** In narrow wizard panels (~430px wide, ~680px tall), optimize for vertical density. Every pixel must earn its place.

**Why:** v1 "The Showcase" assumed a full-width product page. In the actual wizard panel, the hero image ate 50% and pushed pricing/form/CTAs below the fold. Took three iterations to fix. See [[order-page-redesign]].

**How to apply:**
- Merge related data onto the same line (quantity + unit price, total + delivery estimate)
- Hairline dividers (`border-b border-border`) instead of card containers — saves ~16px per section
- Labels in placeholders ("Name *" not a separate `<label>` row) — saves ~20px per field
- Inline thumbnails with text (64px + specs text) instead of hero image + separate pill row
- Integrate progress indicators into existing rows (tier bar inside stepper, not a separate card)
- `text-[11px]` for tertiary info (tier details, trust badges)

**Do NOT apply to full-width contexts** (standalone pages, modals, success states). Density is a response to constraint, not a default.

## Form Width Discipline

**Rule:** In panels wider than ~450px, constrain content: `max-w-lg mx-auto` (512px) for form areas, `max-w-xs mx-auto` (320px) for CTAs. Never let buttons stretch to full panel width.

**Why:** After the ORDER panel was widened to 50%+, a 700px-wide black button looked "not elegant, not well thought out" — like a Bootstrap template. See [[order-page-redesign]].

**How to apply:**
- `max-w-lg mx-auto w-full` on scrollable form content areas
- `max-w-xs mx-auto` on CTA buttons
- Footer elements (inquiry link, trust stack): center-aligned via `flex flex-col items-center`
- 2x2 input grids and payment radio cards are fine at 512px — natural fill
- In narrow panels (~420px), full-width is correct; this rule is for wide panels only

## Timeline Simplicity

**Rule:** Workflow timelines use minimal numbered text in a grid. No cards, status dots, arrow connectors, "You are here" badges, or bordered active states.

**Why:** Luke called the StepCard-based timeline "word vomit." Inconsistent card heights (active card had border + subtitle + badge, others didn't) made it look unbalanced.

**How to apply:**
- `grid grid-cols-2` with: number + label + optional subtitle
- No card backgrounds, borders, or padding around steps
- No status dots or arrow connectors — spatial position implies order
- Bold/foreground color on active step is enough (no "You are here" text)
- Same layout for desktop and mobile
- The ORDER timeline is a Carter requirement at exactly 4 steps — do not expand

## Mobile ORDER Layout

**Rule:** Mobile ORDER uses `OrderShowcase` on top (45% height) with thumbnail selectors, not the default `PreviewPanel`.

**Why:** Default mobile stacked layout (PreviewPanel + wizard) caused duplicate "Back to Edit" buttons and no design selector thumbnails.

**How to apply:**
- `HatAppCore.tsx`: `h-[45%]` OrderShowcase on top, `flex-1 overflow-y-auto` form below
- `HeroHatImage` is `hidden lg:flex` (desktop in-form only)
- `OrderShowcase PhaseImage`: `max-h-[30vh] lg:max-h-[60vh]`
- Thumbnail strip: `mt-2 lg:mt-4`
- CTA: `w-full` on mobile, `lg:max-w-xs` centered on desktop

## Safe Area Padding Stack

**Rule:** Never combine `pb-safe-nav` with another `pb-*` Tailwind class. Use `calc()` inline style instead.

**Why:** Both target `padding-bottom`, so the last one wins. On non-iOS browsers `env(safe-area-inset-bottom)` resolves to 0, leaving zero bottom padding. The order page footer had `pb-6 pb-safe-nav` — in Chrome mobile simulator, the trust stack was flush with the edge.

**How to apply:**
```tsx
style={{ paddingBottom: "calc(1.5rem + env(safe-area-inset-bottom, 0px))" }}
```
This guarantees the base padding is always present, with safe area added on iOS.

## Sources

- Memory: `feedback_purpose_built_layouts.md`, `feedback_design_density.md`, `feedback_form_width_discipline.md`, `feedback_timeline_simplicity.md`, `feedback_mobile_order_layout.md`, `feedback_safe_area_padding_stack.md`
- Related: [[order-page-redesign]], [[stripe-checkout]]
