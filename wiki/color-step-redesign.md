---
type: decision
title: "Color Step — Palette Bar with Segmented Tabs"
date: 2026-03-28
status: active
tags: [color, wizard, ux, design-system]
superseded_by: ""
---

# Color Step — Palette Bar with Segmented Tabs

## Context

The original Color step used four identical accordion sections — one per hat region (crown, bill, logo, rope). Users expanded each accordion to pick a color. The regions are interdependent (bill often matches crown, logo inherits or overrides), but accordions hid these relationships by collapsing them into separate panels.

## Decision

Replaced accordions with a **Palette Composer** pattern using a segmented tab control (PaletteBar) that matches the app's `StepTabs` visual language.

**PaletteBar v2** (`components/wizard/color/PaletteBar.tsx`):
- Segmented control: `bg-secondary rounded-xl` container, `bg-card shadow-sm` active pill — same pattern as StepTabs and StructureStep OptionPills
- Color shown as `w-3 h-3 rounded-full` indicator dot next to the region label
- Unset state: label text only, no dot, no visual noise
- Equal-width `flex-1` tabs (removed earlier crown/bill flex-[2] distinction)
- Clear button: small X badge on active tab when color is set, calls `onClearRegion`

**Clear handling** per region:
- Crown/Bill: `setFabricCrownColor('')` / `setFabricBillColor('')`. Bill also re-links to crown via `MATCH_BILL_TO_CROWN` dispatch.
- Logo: `setIncludeLogoColor(false)` (shows "Original")
- Rope: `setRopeColorValue('') + setIncludeRopeColor(false)`

**Bug fix:** `isUnset = region.isNone || !region.value` catches both explicit "none" (logo) and uninitialized empty-string state. Without the `!region.value` check, empty-string colors rendered as invisible white boxes.

## Alternatives Considered

- **Accordion sections (original)**: Generic, hid inter-region color relationships, four identical panels felt repetitive.
- **Color-filled block buttons with hatching** (PaletteBar v1): First redesign attempt. Color-filled buttons with diagonal hatching for "no color" state. Looked disconnected from the app's segmented-control tab style. Tried 2026-03-28, restyled within 24 hours.
- **Side-by-side color wells**: Would require horizontal space that doesn't exist on mobile. The segmented control stacks naturally.

## Consequences

- All four regions are visible simultaneously as tabs, making relationships obvious.
- The segmented-control pattern (`bg-secondary` container + `bg-card shadow-sm` active pill) is now the standard for in-step selection UI, shared by StepTabs, OptionPills, and PaletteBar.
- Smart color generation (6 AI variations) is gated by the [[wizard-navigation|generation gate]] — colors are only generated after the base hat exists.
- The [[ui-patterns|border-not-ring]] rule applies to any color swatches rendered inside the picker below the palette bar.

As of April 2026: 14 PaletteBar tests, 42 total color step tests passing.

## Key Files

- `src/components/wizard/color/PaletteBar.tsx` — segmented tab control
- `src/components/wizard/color/ColorStep.tsx` — orchestrates PaletteBar + picker
- `src/stores/HatStore.ts` — color state management, `MATCH_BILL_TO_CROWN`

## Sources

- Color step redesign project (2026-03-28 to 2026-03-29)
- PaletteBar v1 -> v2 restyle feedback
