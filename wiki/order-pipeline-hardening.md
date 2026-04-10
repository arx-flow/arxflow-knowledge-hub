---
type: war-story
title: "Order Pipeline Hardening"
date: 2026-04-09
ticket: ARX-208
severity: critical
tags: [order-pipeline, stripe, webhook, sentry, reliability]
---

# Order Pipeline Hardening

## Symptoms

Scout audit of all 3 order flows (Stripe checkout, Shopify storefront, free admin bypass) revealed the webhook was silently swallowing failures. Customer paid, Stripe received 200 OK, but the order was never fulfilled — no PDF, no email, no admin notification. The failures were invisible: no Sentry alerts, no retry attempts, no way to discover them without manually comparing Stripe payments against DB records.

## Investigation

Three P0 bugs in the webhook handler:

1. **`prisma.order.update` (mark-paid) was outside try/catch.** A DB failure during the status update returned a 500 to Stripe, but the error was unstructured. Worse, if the update succeeded but `fulfillOrder()` threw, the catch block returned 200 — telling Stripe "all good, don't retry."

2. **`getStripeClient()` called before try/catch.** If `STRIPE_SECRET_KEY` was missing, the route threw an unhandled exception — Stripe saw a 500 but with no structured logging on our side.

3. **Fire-and-forget `fulfillOrder()` calls.** The admin bypass path and parts of the inquiry path called `fulfillOrder()` without awaiting — if it threw, the error vanished into the void. This was the root cause of a production order showing `status=failed` on the first admin bypass test (order `ORD-MNSS9UGF-DUBW`, April 10).

Broader audit findings: no state machine (raw string status comparisons), no retry on PDF generation, no admin alerting, no reconciliation mechanism, and the main `order.ts` was a 736-line god function mixing domain logic, PDF generation, email sending, and Shopify submission.

## Root Cause

The core problem was treating order fulfillment as a best-effort operation. The webhook returned 200 after *starting* fulfillment, not after *completing* it. Combined with fire-and-forget async calls, this created a gap where paid orders could silently disappear.

## Fix

Comprehensive refactor on branch `feat/order-pipeline-hardening`. The 736-line `order.ts` was decomposed into focused modules:

| Module | Responsibility |
|--------|---------------|
| `order/state-machine.ts` | `ORDER_STATUS` constant + `transitionOrderStatus()` — prevents illegal transitions |
| `order/fulfillment.ts` | Extracted fulfillment pipeline, PDF retry (2 attempts), zero fire-and-forget |
| `order/email-sender.ts` | Critical vs optional email separation |
| `order/alerting.ts` | `notifyOrderFailure()` — Sentry + email to systems@ + Concho team |
| `order/reconciliation.ts` | `findOrphanedOrders()` + `findStuckOrders()` (cron-ready) |
| `order/types.ts` | `OrderHat`, `PAYMENT_METHOD`, `PAYMENT_STATUS`, `ORDER_STATUS` |
| `order/index.ts` | Barrel re-export |

**Webhook fixes:** Returns 500 (not 200) on any transient failure so Stripe retries. On post-payment fulfillment failure, marks order `needs_attention` and fires `notifyOrderFailure()`.

**Health endpoint extended:** `/api/health` now reports order stats (recent failures, orphaned orders).

Result: 736 -> 344 lines in the main module. 122 test suites, 1,844 tests passing. Zero TS errors, zero lint errors.

## Lesson

**Webhooks must return error codes on failure, not success codes.** This sounds obvious, but it's easy to write a try/catch that returns 200 in the catch block "to avoid Stripe retrying." Stripe's retry mechanism is the safety net — silencing it means paid-but-unfulfilled orders with no recovery path.

**Never fire-and-forget async operations that have side effects.** Always `await`. If the operation fails, you need to know about it, log it, and potentially retry. The `await` on the admin bypass path is what caught the first production failure — previously it would have silently died. This lesson prompted ARX-208 to audit all remaining fire-and-forget patterns across the codebase.

**State machines prevent illegal transitions.** Raw string comparisons like `status === 'pending'` scattered across files invite bugs. `transitionOrderStatus()` centralizes the rules and throws on invalid transitions.

See also: [[stripe-checkout]], [[stripe-production-gotchas]], [[free-admin-checkout]]

## Sources

- Memory: `project_order_pipeline_hardening.md`, `project_order_pdf_decoupling.md`, `feedback_no_fire_and_forget.md`
- Spec: `specs/order-pipeline-hardening-agent-team.md`
- Linear: ARX-208
