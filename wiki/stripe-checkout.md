---
type: integration
title: "Stripe Checkout"
tags: [stripe, order-pipeline, auth, vercel]
status: production
last_verified: 2026-04-10
---

# Stripe Checkout

## Overview

Stripe Checkout handles payments for the ArxFlow hat designer. Two order paths exist: **Pay via Stripe** (hosted Checkout page with deposit or full payment) and **Get a Quote** (inquiry-only email/PDF, no payment). Both paths converge on the same `fulfillOrder()` pipeline for PDF generation and email delivery.

As of April 2026, live in production via PR #192 (merged April 8).

## Architecture

**Session creation flow:** Client POSTs to `/api/stripe/checkout/route.ts` with order details. The route creates a pending DB `Order` record, then creates a Stripe Checkout Session. If session creation fails, the Order record is cleaned up. Orphaned Stripe sessions expire in 24h — this direction (DB first, then Stripe) was chosen over Stripe-first to avoid lost orders on DB failure.

**Key files:**
- `lib/pricing.ts` — `PRICING_TIERS`, `getPricingTier()`, `calculateDesignPrice()`, `calculateOrderTotal()`, `formatCents()`
- `lib/services/stripe.ts` — lazy Stripe singleton (same pattern as `openai.ts`)
- `api/stripe/checkout/route.ts` — POST creates pending Order + Stripe session
- `api/webhooks/stripe/route.ts` — signature verification, mark paid, call `fulfillOrder()`, mark failed + Sentry on error
- `app/actions/order.ts` — `fulfillOrder()` extracted from `submitOrder()`, shared by inquiry and webhook paths
- `app/order/success/page.tsx` + `cancel/page.tsx` — Stripe redirect targets
- `lib/order/types.ts` — `PAYMENT_METHOD`, `PAYMENT_STATUS` constants (no raw strings)

**DB schema additions:** 5 nullable fields on `Order`: `paymentMethod`, `paymentStatus`, `stripeSessionId`, `stripePaymentIntentId`, `amountPaidCents`. Plus `depositPercent` (Int) and `orderTotalCents` (Int) for deposit tracking.

**Webhook flow:**
1. Stripe sends `checkout.session.completed` to `www.arxflow.com/api/webhooks/stripe`
2. Route verifies signature, finds Order by `stripeSessionId`
3. Sets `paymentStatus='paid'` **before** calling `fulfillOrder()` (idempotency on retry)
4. `fulfillOrder()` handles PDF, emails, optional Shopify submission
5. On failure: marks `needs_attention`, calls `notifyOrderFailure()` — see [[order-pipeline-hardening]]

## Pricing Model

Per-style, per-color pricing. MOQ 100 per design. As of April 2026:

| Quantity | Unit Price |
|----------|-----------|
| 100-299 | $15.00 |
| 300-575 | $13.50 |
| 576-1151 | $10.50 |
| 1152+ | $9.50 |

Deposit options: 50% (default) or pay in full. `depositPercent` sent to checkout route; server applies multiplier. Stripe line items labeled "(50% Deposit)" when applicable.

Pricing lives in `apps/web/src/lib/pricing.ts`, not `packages/hat-specifications/` — only the web app consumes it.

## Constraints

- **Webhook URL must use `www.arxflow.com`** — Vercel 307-redirects non-www, Stripe doesn't follow redirects. See [[stripe-production-gotchas]].
- **`NEXTAUTH_URL` required in Vercel production** — without it, `getAppUrl()` returns deployment-specific URL. See [[stripe-production-gotchas]].
- **No `@stripe/stripe-js` browser SDK** — server-side redirect pattern only. No client-side Stripe Elements.
- **Embed checkout** uses postMessage bridge to Shopify parent (`createCheckoutRequestMessage`) instead of redirect.
- **Admin bypass** — authenticated admins get $0 checkout. See [[free-admin-checkout]].
- **Float boundary:** `getPricingTier(299.9)` returns null (intentional integer boundary gap).
- `formatCents()` lacks comma separators ($1500.00 not $1,500.00) — known minor issue.

**Env vars:** `STRIPE_SECRET_KEY`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOK_SECRET`, `NEXTAUTH_URL` (must be `https://www.arxflow.com`).

## History

- **2026-04-05:** Initial implementation — two-path order flow, deposit options, volume pricing
- **2026-04-06:** [[order-page-redesign]] — complete UX overhaul of the ORDER phase
- **2026-04-07:** Production readiness pass — +64 tests, 3 P0 bugs found via test-writing (webhook try/catch gaps, missing Stripe key guard, disabled prop on quick-pick buttons)
- **2026-04-08:** Deployed to production. Webhook www fix + NEXTAUTH_URL fix same day. All failed deliveries recovered via Stripe dashboard resend.
- **2026-04-09:** [[order-pipeline-hardening]] — state machine, retry, alerting, reconciliation
- **2026-04-10:** [[free-admin-checkout]] — $0 bypass for admin testing. Simplify pass: `baseOrderData` dedup, await fulfillment, deferred auth.

## Sources

- Memory: `project_stripe_checkout.md`, `feedback_stripe_webhook_www.md`, `feedback_nextauth_url_vercel.md`
- Specs: `specs/stripe-checkout-integration.md`, `specs/stripe-checkout-agent-team.md`, `specs/stripe-final-pass-agent-team.md`
