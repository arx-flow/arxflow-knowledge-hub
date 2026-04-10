---
type: decision
title: "Mobile Layout — From Drawer to Inline Stacked"
date: 2026-03-22
status: active
tags: [mobile, ux, wizard, embed]
superseded_by: ""
---

# Mobile Layout — From Drawer to Inline Stacked

## Context

The original mobile layout used a bottom-sheet drawer (shadcn `Drawer` component) that slid up from the bottom of the screen when users needed to interact with wizard options. The hat preview occupied the full viewport, and the drawer overlay contained the wizard controls.

Real user testing on the Concho Shopify storefront (Luke's brother-in-laws) revealed the drawer was frustrating. The dropdown kept closing while users were browsing options.

## Decision

Replaced the bottom-sheet drawer with an inline stacked layout: sticky image section at top + scrollable wizard section below.

**Why the drawer failed:** The drawer's `onTouchStart` handler on the entire container captured ALL touch events and interpreted >40px vertical swipes as open/close gestures. This hijacked normal scrolling within wizard steps, collapsible section interactions, and dropdown selections. The overlay pattern itself added friction to a step-by-step wizard that benefits from permanently visible, scannable options.

**Current responsive approach:**
- **Mobile (<1024px)**: Inline stacked — preview image at top (`flex-shrink-0 max-h-[60dvh]`), wizard options scrollable below. All options permanently visible, no overlay.
- **Desktop (>=1024px)**: `ResizablePanelGroup` with draggable divider between wizard (left) and preview (right). Resize handle is [[ui-patterns|invisible by default]] with subtle hover/drag states.
- **Breakpoint**: `lg:` (1024px). Pattern: base mobile styles, `lg:` override for desktop. Device detection via `subscribePhoneDrawerEligibility()` in `lib/responsive/drawer-device.ts`.

## Alternatives Considered

- **Half-sheet with reduced height**: Still suffers from touch hijacking and the overlay friction problem. Smaller sheets make wizard content cramped.
- **Tab-based mobile with swipe navigation**: Adds horizontal gesture complexity. Wizard steps are sequential, not parallel — tabs suggest equal-weight choices.
- **Accordion collapse for wizard steps**: Tested implicitly in the Structure step ([[ui-patterns|OptionPills/StructureSection]]). Works for sub-sections within a step but not for the top-level wizard navigation.

## Consequences

- All wizard steps must use `WizardStepContainer` for scroll behavior. Custom scroll patterns are banned.
- The [[design-system]] dual-render pattern (desktop grid + mobile carousel with CSS visibility) is the standard for selection UIs.
- Navigation footers must use `pb-safe-nav lg:pb-0` for iOS safe area insets.
- Interactive elements use shadcn UI exclusively — no custom dropdowns with `fixed inset-0` backdrops (these recreate the drawer's touch-hijacking problem).
- Minimum button heights: all buttons `min-h-[48px]`, icon buttons add `p-3`.
- The embed route shares identical layout after the [[design-system|embed styling unification]]. No separate mobile behavior for embedded vs standalone.

## Key Files

- `src/components/layouts/` — app header, layout orchestration
- `src/lib/responsive/drawer-device.ts` — `subscribePhoneDrawerEligibility()`
- `src/components/ui/resizable.tsx` — invisible resize handle customization

## Sources

- User testing feedback (Concho storefront, March 2026)
- Mobile drawer removal feedback
- Invisible resize handle feedback
