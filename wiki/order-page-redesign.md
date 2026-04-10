---
type: decision
title: "Order Page Redesign"
date: 2026-04-06
status: active
tags: [ux, order-pipeline, wizard, design-system, mobile]
superseded_by: ""
---

# Order Page Redesign

## Context

The ORDER phase had a flat hierarchy with equal-weight elements fighting for attention. Specific problems: button-only quantity stepper (no direct input), 8-step timeline dominating scroll, two competing CTAs of equal visual weight, contact form buried after pricing. The generic `ResizablePanelGroup` layout made the gallery panel feel "cheap, not well thought out" — an empty preview area not designed for a checkout experience.

## Decision

Complete UX redesign of the ORDER phase, centered on two principles: commitment escalation (low-stakes fields first, exciting pricing second, decision last) and purpose-built layout (break out of ResizablePanelGroup for checkout).

**Layout:** Large showcase LEFT (flex-1, `bg-secondary/30 rounded-2xl`) + compact form RIGHT (`w-[420px]` fixed). No resize handle. See [[checkout-ui-patterns]] for the full pattern. Mobile: `OrderShowcase` on top (45% height) + scrollable form below.

**Section reorder:** HeroHatImage -> Contact Form (moved up) -> Quantity -> Price hero -> Payment options -> Timeline -> CTA. Contact first because it's low-commitment and creates investment before the pricing decision.

**Component decomposition:**
- `OrderShowcase.tsx` — large hat image + thumbnail strip (left panel, MobX observer)
- `HeroHatImage.tsx` — compact thumbnail + spec summary (desktop in-form only, `hidden lg:flex`)
- `QuantityStepper.tsx` — editable input + quick-pick pills [100, 250, 500, 1000] + integrated tier bar
- `InlineContactForm.tsx` — all 4 fields flat (name, email, phone, company), no collapsible sections
- `OrderTimeline.tsx` — condensed 4-step grid (Carter requirement)
- `OrderConfirmation.tsx` — orchestrator, down from 541 -> 282 lines

**Quantity:** Editable text input (click-to-type) replacing the old span display. Quick-pick pills are human-friendly rounds (100, 250, 500, 1000), not tier breakpoints. Tier bar constrained to `max-w-xs`.

**Timeline:** 4 steps in a 2x2 numbered grid: Review & Approve -> Sample Mockups -> Production -> QC & Delivery. No cards, dots, arrows, or badges — see [[checkout-ui-patterns]] for why. This is a Carter requirement; do not expand back to 8 steps.

**CTA:** Single primary "Pay $X Deposit" button. "Submit Inquiry" demoted to text link below. Trust stack: "Secure checkout via Stripe . Confirmation sent instantly."

## Alternatives Considered

**v1 "The Showcase"** — Full hero image treatment in the wizard panel. Failed because a ~430px sidebar is not a product page; the image ate 50% of viewport and pushed everything below the fold.

**v2 "The Invoice"** — Compact density with inline thumbnails and hairline dividers. Everything above the fold, but the gallery panel on the right still felt cheap. User feedback: "better but still not great."

**Keeping the ResizablePanelGroup** — Rejected because the generic split-panel with drag handle communicates "configure" not "buy." The ORDER phase is fundamentally different from the wizard steps and deserves its own layout.

## Consequences

- **The purpose-built layout pattern is now established** for non-wizard phases. EDIT phase already has `EditShowcase` following the same recipe. See [[checkout-ui-patterns]].
- **Mobile layout diverges** from the default PreviewPanel stacked layout — ORDER uses OrderShowcase on top instead. Any changes to mobile layout must account for this special case in `HatAppCore.tsx`.
- **Framer Motion dependency** added (`motion` v12.38.0) for shared-element morphs between phases via `PhaseImage` wrapper with `layoutId="hat-preview"`.
- **Deleted components:** `LivePricingCard.tsx` (merged into QuantityStepper), `DesignSpecPills.tsx` (merged into HeroHatImage), `PricingTable.tsx` (zero consumers).

See also: [[checkout-ui-patterns]], [[stripe-checkout]], [[admin-dashboard]]

## Sources

- Memory: `project_order_page_redesign.md`, `project_checkout_showcase_redesign.md`, `project_purpose_built_layouts.md`
- Spec: `specs/order-page-redesign-agent-team.md`
