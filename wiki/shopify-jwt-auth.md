---
type: decision
title: "JWT Auth for Shopify Embed"
date: 2026-03-25
status: active
tags: [shopify, auth, iframe, embed]
superseded_by: ""
---

# JWT Auth for Shopify Embed

## Context

ArxFlow's hat designer runs inside an iframe on Shopify storefronts. The iframe needs to identify the Shopify customer for quota tracking and design persistence. Three auth mechanisms were tried before JWT:

1. **Unsigned DOM attributes**: `data-customer-id="{{ customer.id }}"` in Liquid — spoofable by any visitor with browser devtools.
2. **Popup OAuth flow**: `usePopupAuth.ts` (169 lines) opened a Google OAuth popup from inside the Shopify iframe. Required `SameSite=None; Secure` cookies for cross-origin iframe compatibility.
3. **API key header**: `x-arxflow-api-key` passed from the admin proxy to web API routes — a shared secret, not per-user identity.

All three had problems: unsigned identity was a security hole, popup OAuth was fragile across browsers and blocked by some iframe policies, and the API key provided no customer identity.

## Decision

Use **Shopify App Proxy + JWT** for storefront customer auth.

**Flow**: Extension shell calls `/apps/arxflow/token` (same-origin Shopify proxy request) -> Shopify appends `shop`, `logged_in_customer_id`, `signature` as query params -> shopify-admin backend verifies HMAC-SHA256 -> mints JWT `{ shop, customerId, exp: 5min }` -> shell passes JWT to iframe via `?jwt=` URL param -> iframe uses `Authorization: Bearer` header on API calls.

**Why this works:**
- `logged_in_customer_id` is Shopify-verified (GA since 2022), not client-spoofable
- Same-origin fetch to `/apps/arxflow/...` — no CORS, no cookie issues
- JWT is cryptographically verified on the web app side
- 5-minute TTL limits exposure of JWT in URL/browser history
- Works with both classic and new Shopify customer account systems

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Continue with popup OAuth | Browser restrictions tightening on cross-origin iframes. `SameSite=None` cookies increasingly blocked. UX friction (popup window). |
| Shopify Multipass | Requires Shopify Plus plan. Not available for standard merchants. |
| Shopify App Bridge (storefront) | App Bridge is for admin context only, not storefront. |
| Storefront API tokens | Wrong tool — these authenticate API access, not customer identity. |

## Consequences

**Enabled:**
- Invisible auth — no login popup, quota auto-tied to Shopify account
- Customer identity is cryptographically verified end-to-end
- Rollback is instant — `x-arxflow-api-key` fallback stays in place during migration

**Constrained:**
- JWT appears in iframe URL (browser history/logs) — acceptable given 5-minute expiry
- Shopify strips cookies from proxy requests — JWT-in-URL is the only viable path
- Guest visitors get `cid: null` — fall back to IP-based guest quota

## Production Status

As of March 2026, JWT auth is live on Concho storefront (`conchousa.com/pages/ai-hat-designer`).

**Verified:**
- `GET /apps/arxflow/token` -> 200 (HMAC verify -> JWT mint)
- Decoded payload: `{ shop: "conchohats.myshopify.com", cid: null, iat: ..., exp: ... }`
- Expired JWT -> 401; no auth -> 401
- Env var `ARXFLOW_JWT_SECRET` on both Vercel projects

## Tech Debt Audit

A comprehensive audit (2026-03-25) catalogued all code made dead, deprecated, or redundant by JWT. 8 categories across ~30 files:

| Category | Scope | Status |
|---|---|---|
| **Dead code** | `usePopupAuth.ts` (169 lines), popup callback route, `isTrustedAuthOrigin`, smoke test | Remove after full rollout |
| **Deprecated-in-place** | `x-arxflow-api-key` header check + injection (3 files) | Remove after feature flag |
| **Unsigned identity** | `data-customer-id` DOM attr, client-supplied `customerId` in request body (5 files) | Security debt — remove with JWT PR |
| **Cookie workarounds** | `SameSite: 'none'` config, `AUTH_TRUST_HOST`, edge-safe auth split (3 files) | Keep — standalone `arxflow.com` still needs them |
| **Bridge protocol** | `ARXFLOW_LOGIN_REQUEST_V1` dead for JWT users; `customer.id` field in `INIT_CONTEXT` redundant | Partially obsolete |
| **UI components** | `SignInPromptModal` never shows for JWT users; embed branches in `QuotaModals` unreachable | Behavior change |
| **Tests** | 19 tests across 6 files need JWT path coverage | Update |
| **Documentation** | CLAUDE.md, TECH_MAP.md, 3 agent files reference popup/cookie patterns | Update |

**Cleanup order**: Ship unsigned identity removal with JWT PR -> remove dead code after feature flag -> keep cookie configs indefinitely (standalone app needs them).

## Sources

- `project_shopify_jwt_production.md`
- `project_jwt_tech_debt_audit.md`
- `research_shopify_integration_improvements.md`
