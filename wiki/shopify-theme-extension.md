---
type: integration
title: "Shopify Theme Extension"
tags: [shopify, embed, iframe, auth]
status: production
last_verified: 2026-04-10
---

# Shopify Theme Extension

ArxFlow's storefront presence is a Shopify theme extension that renders a full-screen overlay containing an iframe to `arxflow.com/embed`. The extension itself is a thin shell (~3KB gzip) — all complex UI lives in the iframe.

## Architecture

Two Liquid blocks cooperate:

| Block | Target | Purpose |
|---|---|---|
| **App embed** (`hat-designer-embed.liquid`) | `body` | Overlay shell + iframe + all JS/CSS. Injected on every storefront page. |
| **App block** (`hat-designer.liquid`) | `section` | CTA button ("Customize with AI"). Placed per-page/section via theme editor. |

The embed block owns the overlay DOM and `IframeShellController`. The CTA block is a lightweight trigger — inline `onclick` dispatches `CustomEvent('arxflow:open')`, which the embed block's JS listens for. See [[shopify-embed-patterns]] for why inline onclick is correct.

### 5-Act Flow

1. **Page load**: Embed block registers event listeners. No network calls — see [[shopify-embed-patterns]] on deferring expensive ops.
2. **JWT fetch**: On first overlay open, shell fetches `/apps/arxflow/token` via Shopify app proxy. Shopify appends customer identity; backend verifies HMAC-SHA256 and mints a 5-minute JWT. See [[shopify-jwt-auth]].
3. **Overlay open**: `document.body.appendChild(overlay)` to escape containing blocks, set iframe `src` with `?jwt=` param (lazy, first click only), lock scroll.
4. **Handshake**: Iframe posts `ARXFLOW_READY_V1` -> shell responds `ARXFLOW_INIT_CONTEXT_V1` with shop/customer/product context.
5. **Close**: Escape or X button hides overlay, unlocks scroll. Iframe stays loaded for instant re-open.

### Key Files

| File | Role |
|---|---|
| `apps/shopify-admin/extension-src/hat-designer/src/main.ts` | `IframeShellController` — orchestrates overlay, JWT, bridge |
| `apps/shopify-admin/extension-src/hat-designer/src/bridge.ts` | postMessage validators and message creators |
| `apps/web/src/app/embed/page.tsx` | `/embed` route — iframe entry point |
| `apps/web/src/lib/embed-bridge.ts` | Web-side bridge protocol constants and types |
| `apps/web/src/lib/server/jwt.ts` | `createJwt` / `verifyJwt` |
| `apps/shopify-admin/app/api/proxy/[...endpoint]/route.ts` | Token endpoint + JWT forwarding via app proxy |

## Bundle Constraints

As of April 2026:

| Metric | Value |
|---|---|
| Raw JS size | ~9.2KB |
| Gzip size | ~3.1KB (after overhaul) |
| Shopify limit | 10KB gzip (suggested, not enforced) |
| Headroom | ~6.9KB gzip |
| Liquid size | ~5.5KB / 100KB limit |

- The 10KB limit is `AssetSizeAppBlockJavaScript`, measured as **gzip** (not raw). Severity: `suggestion`. Build script (`build.mjs`) gates on gzip.
- React (45KB+) cannot fit. This constraint is why complex UI lives in the iframe.
- `hat-designer.js` is a committed build artifact. Source changes require rebuild + commit.

Build command: `cd apps/shopify-admin/extension-src/hat-designer && node build.mjs` — **must run from that directory** (CWD determines esbuild entry point resolution).

## Overlay Containing Block Issue

Shopify themes apply `transform`, `contain`, `will-change`, or `filter` on ancestor elements. These create new CSS containing blocks, making `position:fixed` relative to the ancestor instead of the viewport.

**Fix**: `document.body.appendChild(overlay)` before showing. Move the overlay out of the section DOM into body. This is done in `openOverlay()`, not at init time.

## CSP Configuration

The web app's `/embed` route uses `frame-ancestors https:` — a scheme-source wildcard allowing any HTTPS origin to frame it. Merchants use custom domains that can't be enumerated. Replaced 7 hardcoded merchant domains in [[shopify-theme-extension-overhaul]]. Covered by 9 tests in `apps/web/src/__tests__/csp-headers.test.ts`.

## Deploy Checklist

1. Edit TypeScript source in `extension-src/hat-designer/src/`
2. Rebuild: `cd apps/shopify-admin/extension-src/hat-designer && node build.mjs`
3. Commit rebuilt `hat-designer.js` alongside source changes
4. Merge to main — CI validates source/built JS match
5. Run `shopify app deploy` (pushes Liquid + assets to Shopify CDN)
6. **One-time per theme**: Enable app embed block in theme editor -> App embeds
7. **Check merchant custom code**: Concho's hero button uses `arxflow:open` event — must match our event API. See [[shopify-embed-patterns]].

## Merchant Integration Points

Concho's storefront (`conchousa.com`) has merchant-authored Liquid that integrates with our extension:

- **Custom homepage hero button**: `onclick="window.dispatchEvent(new CustomEvent('arxflow:open',{detail:{}}))"` — opens overlay directly without needing a CTA block on that page.
- Any architecture change to the event name or detail shape silently breaks this. Grep Concho theme for `arxflow:open`, `data-arxflow-cta`, `data-arxflow-hat-designer-embed` before merging extension changes.

## Dev Testing Workflow

1. Build extension from correct directory
2. `cd apps/shopify-admin && shopify app dev` (starts tunnel)
3. Visit `PREVIEW_URL/pages/ai-hat-designer` — the theme editor does NOT render live hat designer previews
4. Live storefront: `conchousa.com/pages/ai-hat-designer`

## History

- **Pre-2026-03**: Inline iframe with native fallback runtime (3,800+ LOC). See [[shopify-theme-extension-overhaul]].
- **2026-03-25**: JWT auth shipped via app proxy. See [[shopify-jwt-auth]].
- **2026-04-06**: Overhaul — native fallback removed, migrated to app embed + CTA block architecture. CSP fixed.
- **2026-04-04**: Cart-add integration via postMessage bridge. See [[shopify-cart-checkout-research]].

## Sources

- `project_shopify_jwt_production.md`
- `project_theme_extension_overhaul.md`
- `research_shopify_theme_extension_first_principles.md`
- `reference_shopify_theme_extension_bundle.md`
- `reference_shopify_theme_editor.md`
- `reference_overlay_architecture_first_principles.md`
- `reference_overlay_cross_page.md`
- `reference_concho_custom_page_integration.md`
- `feedback_shopify_extension_build.md`
- `feedback_overlay_containing_block.md`
- `feedback_extension_deploy_checklist.md`
