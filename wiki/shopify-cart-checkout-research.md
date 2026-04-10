---
type: research
title: "Shopify Cart & Checkout Integration"
date: 2026-04-03
status: complete
outcome: partial-adopt
tags: [shopify, stripe, payments, embed]
---

# Shopify Cart & Checkout Integration

## Question

How should ArxFlow handle payments? ArxFlow is a showcase/design tool that routes to merchants for fulfillment — what payment architecture fits the embed (Shopify storefront) and standalone (`arxflow.com`) contexts?

## Approach

Evaluated the full payment landscape: Shopify Cart API, Shopify Storefront API, Stripe Checkout, Stripe Connect, and Shopify App Billing API. Considered 4 phases of maturity from single-merchant to marketplace.

## Findings

### Payment Strategy (decided April 2026)

| Context | Cart creation | Checkout |
|---|---|---|
| **Embed** (iframe in Shopify store) | postMessage -> parent -> `/cart/add.js` | Merchant's Shopify checkout |
| **Standalone** (`arxflow.com`) | Server Action -> Storefront API `cartCreate` | Concho's Shopify checkout |

**Key insight**: ArxFlow doesn't need its own payment processing in Phase 1. It routes to Shopify for fulfillment. Concho is the default/primary merchant. No direct-to-consumer sales.

### Phase 1: Embed Cart-Add (implemented April 2026)

**Flow**: "Add to Cart" button -> `ARXFLOW_CART_ADD_V1` postMessage -> parent extension -> `/cart/add.js` -> redirect to `/cart` -> Shopify checkout.

**Design decisions**:
- Design properties stored as cart line item attributes (Material, Structure, Colors, `_Design ID`). `_` prefix hides from customer at checkout, visible in admin.
- `variantId` from Liquid `data-variant-id` -> bridge context -> `OrderState.shopifyVariantId`
- Locale-aware URLs: `window.Shopify.routes.root + "cart/add.js"` (not hardcoded `/cart/add.js`)
- ACK message (`ARXFLOW_CART_ADD_RESULT_V1`): extension sends `{ success, error?, timestamp }` back to iframe after `/cart/add.js` completes. Replaced initial fire-and-forget optimistic `setTimeout`.

**Silent failure discovered**: `parseInt("gid://shopify/ProductVariant/123", 10)` -> `NaN` -> `JSON.stringify` -> `null`. Shopify rejects silently. Fixed with numeric `id > 0` guard.

**Shopify Cart API validation**:
- `/cart/add.js` format: `{ items: [{ id, quantity, properties }] }` with `Content-Type: application/json`
- `response.ok === true` guarantees item added (no silent success-but-not-added)
- Error codes: 422 (stock), 404 (invalid variant), 400 (bad sections param)
- No hard rate limits on Ajax API

### Phase 2: Standalone Cart-Add (future)

Needs from Concho's Shopify Admin:
- "Custom Hat Design" product with price + variant
- Storefront API access token (scopes: `unauthenticated_write_checkouts`, `unauthenticated_read_product_listings`)
- Server Action calls `cartCreate` mutation -> returns `checkoutUrl` -> redirect

### Future Phases

- **Phase 3**: Merchant SaaS billing — Shopify App Billing API for Shopify merchants, Stripe Billing for non-Shopify
- **Phase 4**: Marketplace — Stripe Connect (Express accounts, destination charges). Migration from Phase 2 is additive.

### Stripe Research

- Shopify Payments IS Stripe under the hood — no conflict with ArxFlow having its own Stripe account
- Stripe processing: 2.9% + $0.30 domestic, +1.5% international
- Connect Express: +$2/mo per active account + 0.25% + $0.25 per payout
- All recommended approaches (Checkout, Elements) qualify for PCI SAQ A

### Adversarial Review Findings

4-agent review on `feat/shopify-cart-add` branch (April 2026):

**Accepted for v1**:
- Hard `/cart` redirect breaks AJAX cart drawer themes (fix: Section Rendering API in v2)
- Variant ID is page-load snapshot (wrong if customer changes variant selector after load)
- Cart button disappears after "Start New Design" (`shopifyVariantId` cleared on reset)
- Empty `catch {}` in `handleCartAdd` — no telemetry on failures

**Fixed immediately**:
- Fire-and-forget postMessage (no ACK) -> added `ARXFLOW_CART_ADD_RESULT_V1` response message
- Hardcoded `/cart/add.js` -> locale-aware via `window.Shopify.routes.root`

**Cross-agent contract lesson**: Extension and web agents passed unit tests independently, but the extension agent stripped `timestamp`/`error` from the ACK payload during compaction. Web-side validator (`isFiniteNumber(value.timestamp)`) would have rejected every ACK. Lead caught in review. Field-level contract validation is critical for shared message protocols.

## Outcome

Phase 1 (embed cart-add) implemented with ACK protocol. Phase 2 deferred pending business answers from Carter (pricing model, quantity rules, fulfillment needs). Stripe research archived for Phase 3/4 reference. See [[shopify-theme-extension]] for the broader integration architecture.

## Open Questions

- Price: flat rate or variable by material/style?
- Quantity: single-unit retail or minimum order?
- What does Carter need for fulfillment: just order properties, or also design image/PDF?
- Existing product on conchousa.com to use, or create new?

## Sources

- `project_shopify_cart_checkout.md`
