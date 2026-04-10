---
type: pattern
title: "Shopify Embed Patterns"
tags: [shopify, embed, iframe, deployment]
confidence: proven
---

# Shopify Embed Patterns

Hard-won rules for working with ArxFlow's Shopify theme extension. Each rule traces to a production incident or validated investigation.

## Overlay Must Use body.appendChild

**Rule**: Always move overlay elements to `document.body` before showing them. Never rely on `position:fixed` within a theme section.

**Why**: Shopify themes apply `transform`, `contain`, `will-change`, or `filter` on ancestor elements. These create new CSS containing blocks, making `position:fixed` relative to the ancestor instead of the viewport. Discovered on Concho storefront — the store header rendered above the overlay despite `z-index:2147483646`.

**How to apply**: Call `document.body.appendChild(overlay)` in `openOverlay()`, not at init time. Keep the overlay in the section DOM for Shopify lifecycle management until it's actually needed. See [[shopify-theme-extension]] for the full overlay architecture.

## Never Use iframe-Internal Padding for Parent Offsets

**Rule**: When compensating for parent page header overlap on an embedded iframe, use `margin-top` on the parent container. Never pass header height into the iframe as padding.

**Why**: Passing the full header height (125px) as iframe `paddingTop` created a massive visual gap. The actual overlap was only 5px (header bottom 125px - body padding 120px). The correct value is `Math.max(0, headerBottom - containerTop) + breathing_room`.

**How to apply**: Compute overlap on the parent side where both positions are known. Apply as `margin-top` on the container element. The iframe content should have zero awareness of the parent page's header.

## Defer Everything in App Embed Blocks

**Rule**: App embed blocks (`target: body`) inject on every storefront page. Never make network calls or do heavy computation in `mount()` / `initEmbed()`. Defer to first user interaction.

**Why**: The JWT fetch was firing on every page load — homepage, collections, cart — even though 99% of visitors never open the designer. Fixed by moving to `fetchJwtOnce()` called from `connect()` (first overlay open only).

**How to apply**:
- `initEmbed()` / `mount()`: register event listeners, check localStorage. No network calls.
- `connect()` / `openOverlay()`: OK for one-time setup needing network.
- Use a `_fetched` flag pattern for fire-and-forget async operations that run once.

## Inline onclick Is Correct for CTA Blocks

**Rule**: App blocks (`target: section`) cannot use `{% javascript %}` or `{% stylesheet %}` tags. Inline event handlers are the correct pattern.

**Why**: Shopify's `AppBlockValidTags` theme check explicitly forbids `{% javascript %}` in app blocks. The CTA block intentionally omits `"javascript"` from its schema (the embed block owns all JS). Shopify storefronts do NOT enforce strict `script-src` CSP that would block inline handlers — the CSP docs often cited are for Hydrogen (headless), not the Online Store channel.

**How to apply**: Do not refactor the CTA block's `onclick="window.dispatchEvent(new CustomEvent('arxflow:open',{detail:{}}))"` to use external JS or `{% javascript %}` tags. The inline pattern is intentional and validated against Shopify dev docs (April 2026).

## Build From Correct Directory

**Rule**: `build.mjs` must run from `apps/shopify-admin/extension-src/hat-designer/` directory. Wrong CWD silently produces a bundle from stale/wrong source.

**Why**: P0 incident (2026-03-22) — deployed stale JS with hardcoded Cloudflare tunnel origin. Second incident: JWT code in TypeScript source but missing from built JS due to wrong CWD. esbuild resolves `src/main.ts` relative to CWD.

**How to apply**: Always `cd apps/shopify-admin/extension-src/hat-designer && node build.mjs`. CI enforces source/built match. Pre-commit hook blocks commits when source changes without rebuilt JS staged.

## Extension Deploy Has Merchant Blast Radius

**Rule**: Architecture changes to the theme extension can silently break merchant custom code. Always check integration points before merging.

**Why**: PR #188 changed from `data-arxflow-cta` click to `arxflow:open` CustomEvent. Concho's hero button referenced the old selector. Took 3 CI failures + manual merchant code update.

**How to apply — deploy checklist**:
1. Edit TypeScript source, rebuild, commit `hat-designer.js`
2. Merge to main, run `shopify app deploy`
3. Enable app embed block in theme editor (one-time per theme, not automatic)
4. Grep Concho theme for: `arxflow:open`, `data-arxflow-cta`, `data-arxflow-hat-designer-embed`
5. Verify merchant hero button still works

**CI pitfalls discovered (April 2026)**:
- `node-version-file: .node-version` doesn't exist — use `node-version: 20`
- Shopify CLI not installed globally in CI — must `pnpm add -D @shopify/cli @shopify/app`
- GitHub Actions `rerun` uses workflow from original commit SHA, not latest

## Compiled JS Is a Checked-In Artifact

**Rule**: `extensions/hat-designer/assets/hat-designer.js` must be committed alongside source changes. `pnpm build` does NOT rebuild the theme extension.

**Why**: Shopify CDN serves the committed JS file. If source changes but JS isn't rebuilt, production runs stale code. CI catches staleness but the error message is confusing.

**How to apply**: Edit source -> `cd apps/shopify-admin/extension-src/hat-designer && node build.mjs` -> commit both source and built JS in the same commit.

## Sources

- `feedback_overlay_containing_block.md`
- `feedback_iframe_padding_vs_margin.md`
- `feedback_defer_expensive_ops_embed.md`
- `feedback_shopify_inline_onclick.md`
- `feedback_shopify_extension_build.md`
- `feedback_extension_deploy_checklist.md`
- `reference_overlay_cross_page.md`
- `reference_concho_custom_page_integration.md`
