---
type: research
title: "Shopify Integration Improvements — App Proxy JWT & Full-Page SPA"
date: 2026-03-25
status: complete
outcome: partial-adopt
tags: [shopify, auth, embed, architecture]
---

# Shopify Integration Improvements — App Proxy JWT & Full-Page SPA

## Question

What are the highest-value improvements to ArxFlow's Shopify storefront integration? Evaluated 26+ ideas, narrowed to two architecturally significant patterns.

## Approach

Research session evaluating feasibility of each pattern against Shopify's app proxy documentation, CSP rules, and platform constraints. Validated routing, identity params, testing strategy, and failure modes.

## Findings

### #1 — App Proxy JWT (adopted)

**Architecture**: Shopify app proxy routes storefront requests through Shopify's servers to our backend, appending verified identity params.

**Routing** (confirmed):
- `/apps/arxflow/token` -> `/api/proxy/token?shop=...&logged_in_customer_id=...&signature=...`
- All nested paths forwarded. All HTTP methods with body preserved.
- Identity params are **query string** (not headers): `shop`, `logged_in_customer_id`, `path_prefix`, `timestamp`, `signature`
- TOML config already deployed: `[app_proxy]` with `url = "/api/proxy"`, `subpath = "arxflow"`, `prefix = "apps"`

**Auth flow**: Shell calls `/apps/arxflow/token` (same-origin) -> backend verifies HMAC-SHA256 -> mints JWT -> shell passes to iframe via `?jwt=` URL param -> iframe uses `Authorization: Bearer`.

**Identity**: `logged_in_customer_id` is GA since 2022, numeric ID (not GID), empty string for guests. Session clears immediately on logout. Works with both classic and new customer accounts.

**Security upgrade over prior approach**: `data-customer-id` was unsigned/spoofable. JWT is cryptographically verified. See [[shopify-jwt-auth]] for the full decision record.

**Testing**: HMAC algorithm is deterministic — generate valid signatures locally for full CI coverage without Shopify. E2E via dev store + `shopify app dev` tunnel.

**Rollback**: Additive — `x-arxflow-api-key` fallback stays. Feature flag toggle = instant rollback.

**Implementation**: 1 new file, 7 modified files, ~100 lines total delta.

### #2 — Full-Page SPA via App Proxy (shelved for now)

**Architecture**: Serve the entire hat designer as a page at `shop.com/apps/arxflow/wizard`, eliminating the iframe entirely.

**Confirmed capabilities**:
- External `<script>` loads (no CSP sandbox for proxies)
- `Content-Type: text/html` = no theme wrapping; `application/liquid` + `layout:true` = store header/footer
- Same-origin fetch to ALL `/apps/arxflow/**` paths from JS
- POST/PUT/DELETE through proxy with body + identity params on every request
- SSE/WebSocket: NOT through proxy (buffered) — direct to `arxflow.com` with JWT
- Cookies stripped. **10KB JS limit does NOT apply**. No documented response size limit.

**UX improvement**: No scroll jank, full viewport, no header overlap. Standard pattern for customization apps.

**Why shelved**: JWT (#1) was zero-risk and solved the immediate auth problem. Full-page SPA requires more work (routing, SSR, asset serving) and is a bigger architecture change. JWT works alongside the existing iframe overlay.

### Killed Ideas

| Idea | Why killed |
|---|---|
| Native DOM wizard | 10KB bundle limit makes it impossible |
| React as theme asset | 45KB+ runtime, won't fit |
| Shopify Multipass | Requires Shopify Plus plan |
| App Bridge (storefront) | Admin-only, not for storefront |
| Storefront API tokens | Wrong tool — API access, not customer identity |

## Outcome

**Adopted**: App proxy JWT — shipped to production (March 2026). See [[shopify-jwt-auth]].

**Shelved**: Full-page SPA — validated as technically feasible, deferred. Remains a Tier 2 escape hatch if the iframe/overlay model hits limitations. Eliminates the theme extension entirely if pursued.

## Open Questions

- If full-page SPA is pursued, how does the product context (variant ID, product page) get passed without Liquid template context?
- SSE/WebSocket for real-time generation updates would need direct connection to `arxflow.com` — is the JWT sufficient, or does this need a separate auth path?

## Sources

- `research_shopify_integration_improvements.md`
