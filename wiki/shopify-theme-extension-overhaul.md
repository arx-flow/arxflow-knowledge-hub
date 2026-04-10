---
type: decision
title: "Theme Extension Overhaul — Remove Native Fallback"
date: 2026-04-06
status: active
tags: [shopify, embed, iframe, architecture]
superseded_by: ""
---

# Theme Extension Overhaul — Remove Native Fallback

## Context

The Shopify theme extension originally shipped with two parallel rendering paths:

1. **Iframe mode** (default): overlay containing `arxflow.com/embed` iframe.
2. **Native fallback mode**: a full hat designer implemented in vanilla JS within the extension itself — material selectors, structure pickers, color UI, API calls to ArxFlow backend.

Native mode was built when the iframe approach was unproven. By March 2026, iframe mode was stable with auto-reconnect, and native mode had never been activated by a real merchant. It existed as a manual opt-in toggle.

The native runtime was 3,800+ LOC (35KB JS, 8 Liquid snippets, 9 swatch PNGs) and would independently trigger Shopify's `AssetSizeJavaScript` check if the 10KB limit were enforced.

Additionally, the extension used an **app block** (`target: section`) for both the overlay and CTA. App blocks live inside theme sections, which meant the overlay's `position:fixed` was broken by ancestor CSS `transform`/`contain`/`will-change` properties — requiring `document.body.appendChild()` as a workaround. Shopify's recommended pattern for overlays is an **app embed block** (`target: body`).

## Decision

1. **Delete the native fallback runtime entirely.** Replace with a "Designer unavailable" message + retry.
2. **Migrate to app embed + app block architecture.** Embed block renders the overlay shell (body-level), CTA block remains as a per-section trigger.
3. **Replace hardcoded CSP `frame-ancestors` domains with `https:` wildcard.** Merchants use custom domains that can't be enumerated.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Keep native mode, optimize bundle | Still 3,800 LOC of maintenance for a feature no merchant uses. Bundle compression helps but doesn't eliminate the ongoing cost. |
| Single app block (no embed) | App blocks can't escape their containing div — overlay needs body-level injection. The `body.appendChild()` hack works but fights Shopify's DOM model. |
| Enumerate merchant domains in CSP | Breaks on new custom domains. Requires code change + deploy for each merchant onboarding. |
| Remove overlay, keep inline iframe only | Inline iframe had scroll jank, header overlap battles, and required `EmbedScrollForwarder`, `detectHeaderOffset()`, `computeNextHeight()` — all deleted in this overhaul. |

## Consequences

**Enabled:**
- Bundle dropped from ~9.7KB to ~3.1KB gzip (6.9KB headroom for future features like [[shopify-cart-checkout-research|cart-add]])
- Eliminated ~3,800 LOC and 8 Liquid snippets of ongoing maintenance
- Overlay correctly escapes containing blocks without hacks (embed block renders at body level)
- CSP works for any HTTPS merchant domain without code changes
- JWT fetch deferred from mount (every page) to first overlay open — no wasted network calls

**Constrained:**
- No offline/degraded-JS experience for storefront visitors (acceptable — the designer requires network anyway)
- Merchants must enable the app embed block once in theme editor (not automatic after deploy)
- Merchant custom code (Concho hero button) had to be updated from `data-arxflow-cta` click to `arxflow:open` CustomEvent dispatch

**Commits:** `76481dd`, `d053159`, `dcebcc9`, `21104b1`, `41cce09`, `21f6e89` (PR #188).

**Deleted code:** `runtime.ts`, `HatDesigner.ts`, `api.ts`, `ui.ts`, `migration.ts`, `types.ts`, `core/`, `state/`, `EmbedScrollForwarder.tsx`, `detectHeaderOffset()`, `computeNextHeight()`, `handleViewportResize()`, `ARXFLOW_SCROLL_V1`, inline script, header auto-hide CSS.

## Sources

- `project_theme_extension_overhaul.md`
- `research_shopify_theme_extension_first_principles.md`
- `feedback_overlay_containing_block.md`
- `feedback_defer_expensive_ops_embed.md`
- `reference_overlay_architecture_first_principles.md`
