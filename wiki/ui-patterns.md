---
type: pattern
title: "UI Component Patterns"
tags: [ux, design-system, next-js, testing, embed]
confidence: proven
---

# UI Component Patterns

Consolidated rules from production debugging and code review. Each prevents a specific class of regression.

## Rule: Container/Presentational Split — No Hybrids

Components are either smart containers (observer + `useStore`) or pure presentational (props only). Never both.

**Why:** `EmbedIdentityBadge` was initially a hybrid (useStore + bridgeContext prop). Untestable without mocking the entire store. Refactored to pure presentational — 16 tests with zero store mocks. Containers compose presentational children and pass callbacks for side effects (`onSignIn`, `onStartNew`).

**Examples:** Smart containers: `PreviewPanel`, `EditStep`, `MaterialStep`. Presentational: `EmbedIdentityBadge`, `MaterialCard`, `HatTypeCard`, `ImageDisplay`.

## Rule: Dual-Render for Responsive Grid/Carousel

Render BOTH desktop grid and mobile carousel in the DOM, toggled by CSS (`hidden lg:grid` / `lg:hidden`). Extract the card as a shared component to avoid markup duplication.

```tsx
<div className="hidden lg:grid lg:grid-cols-3 gap-2">
  {items.map(item => <ItemCard key={item} />)}
</div>
<Carousel className="lg:hidden">...</Carousel>
```

**Why:** Embla Carousel uses inline transforms that conflict with CSS grid overrides. Fighting the carousel engine causes layout bugs. Dual render with CSS visibility is cheaper than conditional JS rendering.

**Testing:** In jsdom, both containers render (CSS `hidden` has no effect). Use `getAllByText()[0]` instead of `getByText()`. Mock Embla: `jest.mock('embla-carousel-react', ...)`.

Column counts as of April 2026: Material=3, Structure=4, Embellishments=3.

## Rule: Border, Not Ring, in Scroll Containers

Never use `ring`/`ring-offset` for selected states inside carousels, scroll containers, or resizable panels. Use `border-2 border-foreground` (selected) + `border-2 border-transparent` (unselected).

**Why:** `ring` is CSS `box-shadow` rendering outside the border-box. Any ancestor with `overflow: hidden` clips it. Discovered in ARX-163 when embellishment and color swatch outlines were cropped on mobile carousel. Reserve `ring` for focus indicators on static layouts only.

## Rule: Shared Overlay Container

When multiple overlay elements occupy the same screen region (e.g., top-right of preview), use a single `absolute` flex-col container instead of independent absolute positioning per element.

**Why:** Independent positioning causes overlap and requires manual offset coordination (`top-14` to dodge a badge). A shared container handles stacking automatically — absent elements don't leave gaps.

**Application:** In PreviewPanel, `EmbedIdentityBadge` and `GenerationFeedback` share one `absolute top-3 right-3 flex-col items-end gap-2` container.

## Rule: No Unlayered CSS Targeting Embed Layout

Never add unlayered CSS rules in `globals.css` targeting the embed layout container. Unlayered CSS always beats Tailwind's `@layer utilities` in the cascade, silently breaking `h-dvh`, `overflow-hidden`, and other layout utilities.

**Why:** A mobile media query (`body.embed-transparent > *`) with `height: auto` and `overflow: visible` was overriding Tailwind classes, collapsing the fixed viewport model. If an override is needed, scope it narrowly or use `@layer`.

## Rule: Invisible Resize Handle

Resize handles are invisible by default. Subtle 1px hairline on hover, pill indicator on active drag. Wider invisible hit area (4px+) for discoverability.

**Why:** Luke's design preference — resize affordances should be discoverable on interaction, not visually prominent at rest. Uses `data-separator=hover`/`data-separator=active` for progressive disclosure states.

## Rule: Material Step Shows Swatch, Not Hat

On the Material wizard step, the preview panel shows the material swatch texture close-up, never the prerendered hat.

**Why:** User feedback — Material step is about choosing fabric. The `materialSwatchUrl` check must come before `imageDataUri` in `getPreviewImageUrl()`. If this ordering is ever refactored, the invariant is: swatch wins during MATERIAL phase regardless of pipeline state.

## Rule: Preview Image Sizing on the img, Not the Wrapper

Put `max-h-full max-w-full object-contain` on the `<img>` element directly. Match the `LogoPlacementCanvas` approach: wrapper gets `h-full`, img gets parent-relative max constraints.

**Why:** CSS `height: 100%` does not resolve against a parent's `max-height` — only against explicit `height`. Viewport units (`max-h-[60vh]`) use a different reference frame than the flex parent, causing size mismatches with sibling components like the canvas editor.

## Rule: UI Island Consistency

Swappable containers occupying the same visual slot (e.g., `ImageDisplay` vs `LogoPlacementCanvas`) must share identical styling — same background, padding, border, dimensions. Two different backgrounds in the same slot = a bug. Extract a shared wrapper rather than duplicating divergent styles.

**Why:** Mismatched padding changes inner content area dimensions, causing visual jumps on swap even with `h-full`. Discovered during preview panel alignment work (ARX-163).

## Rule: Use Next.js Built-ins

Always use `next/image`, `next/link`, `next/script`, `next/font` instead of raw HTML elements. For data URIs (AI-generated images), set `unoptimized={src.startsWith('data:')}`.

**Why:** Raw `<img>` misses WebP/AVIF optimization, responsive srcSet, and lazy loading. 2.8MB PNG swatches were served unoptimized before migration.

## Rule: next/image src Rewrite in Tests

In Jest/jsdom, `next/image` rewrites `src` from `/swatches/foo.png` to `/_next/image?url=%2Fswatches%2Ffoo.png&w=3840&q=75`. Test assertions must use regex matching both forms: `/swatches(%2F|\/)embellishments/`.

Additional gotchas: `priority` sets `loading="eager"` (not a `priority` attribute). `fill` adds a `sizes` attribute to the rendered `<img>`.

## Rule: Mock shadcn Components, Not Radix

When testing components using shadcn wrappers (ToggleGroup, Switch, Select), mock at `@/components/ui/*` level, not `radix-ui`.

**Why:** shadcn wraps Radix primitives inside context providers. Mocking radix-ui means `React.cloneElement` hits the Provider instead of individual Items, losing props like `_value` and `_onValueChange`.

## Rule: Dark Mode Rejected

Do not default to dark mode. Tested 2026-03-24 with shadcn zinc dark — rejected. Luke prefers light with visual depth (off-white bg, visible borders, darker labels). See [[design-system]] for current tuned zinc values.

## Sources

- ARX-163: Image quality, grid layout, selection clipping (PR #182)
- ARX-167: Code organization by UI region (commit fabca0b)
- Embed styling unification project
- Container/presentational pattern feedback
- CSS layer cascade pitfall debugging
