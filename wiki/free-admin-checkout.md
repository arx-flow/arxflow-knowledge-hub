---
type: decision
title: "Free Admin Checkout"
date: 2026-04-10
status: active
tags: [stripe, auth, order-pipeline, admin]
superseded_by: ""
---

# Free Admin Checkout

## Context

Testing the full order pipeline in production required a real Stripe payment. The existing admin bypass charged $1/design with a real card in live mode — workable but friction-heavy for testing PDF generation, email delivery, and the Shopify submission path.

## Decision

Authenticated admins (checked via `isAdmin(session?.user?.email)`) get a $0 checkout that bypasses Stripe entirely. The order is created directly as `paymentStatus='paid'` with `amountPaidCents=0`, `fulfillOrder()` is awaited (not fire-and-forget), and the user is redirected to the success page.

**Key implementation details:**
- Auth gate uses `auth()` session, never the request body `customerEmail`. See [[stripe-production-gotchas]].
- `baseOrderData` object extracted to deduplicate two `prisma.order.create` calls (Stripe path and admin bypass path) — -18 lines.
- `fulfillOrder()` is `await`ed, not fire-and-forget. The admin path has zero traffic and no retry mechanism, so failures must be caught immediately.
- `auth()` call is deferred behind a `customerEmail === ADMIN_EMAIL` short-circuit pre-filter — avoids the DB round-trip for every checkout request.

**Location:** `apps/web/src/app/api/stripe/checkout/route.ts`

Merged via PR #197 (dev) and PR #198 (main), April 10 2026.

## Alternatives Considered

**$1 test charge** — Original approach. Required a real card in Stripe live mode. Adequate for a one-off test, but adds friction for ongoing pipeline validation.

**Stripe test mode in production** — Not possible; Stripe live and test modes use different API keys and can't coexist on the same endpoint.

**Separate test endpoint** — More surface area to secure, same underlying pipeline. The conditional branch in the checkout route is simpler.

## Consequences

- First production test (order `ORD-MNSS9UGF-DUBW`) revealed a fulfillment failure that would have been silent under the old fire-and-forget pattern. The `await` caught it, status correctly showed `failed`, and ARX-208 was created to audit all remaining fire-and-forget patterns. See [[order-pipeline-hardening]].
- All emails in `ADMIN_EMAILS` get the bypass — adding a new admin to the array grants them free checkout automatically. See [[admin-dashboard]].
- Shopify embed path is unaffected (inquiry-only, no Stripe).

## Sources

- Memory: `project_free_admin_checkout.md`, `feedback_auth_gate_not_body_email.md`
