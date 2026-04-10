---
type: pattern
title: "Stripe Production Gotchas"
tags: [stripe, vercel, auth, cost, deployment]
confidence: proven
---

# Stripe Production Gotchas

Hard-won rules from the first Stripe production deployment (April 8, 2026). Each rule cost real money or real debugging time.

## Webhook Must Use www Domain

**Rule:** Stripe webhook endpoint must be `https://www.arxflow.com/api/webhooks/stripe` (with `www`), never `https://arxflow.com/...`.

**Why:** Vercel redirects non-www to www with HTTP 307. Stripe does not follow redirects — the webhook silently fails with a 307 response. First two production webhook deliveries were lost this way. Orders were paid but never fulfilled until the URL was fixed in the Stripe dashboard and deliveries manually resent.

**How to apply:** When configuring any external webhook (Stripe, Shopify, etc.) or callback URL (OAuth, payment redirects), always use the canonical `www` domain. Verify this after any Vercel domain configuration change.

## NEXTAUTH_URL Required in Production

**Rule:** `NEXTAUTH_URL` must be set to `https://www.arxflow.com` in Vercel production environment variables.

**Why:** Without it, `getAppUrl()` in `lib/env.ts` falls through to `VERCEL_URL`, which is the deployment-specific URL (e.g., `arxflow-frontend-gxwhn9fs4-...vercel.app`). Stripe checkout redirected users to this URL after payment instead of `arxflow.com`. Auth callbacks would also break.

**How to apply:** After any Vercel project setup, domain change, or environment variable audit, verify `NEXTAUTH_URL` matches the canonical production domain (with `www`). This is not optional.

## Never Trust Request Body for Auth Decisions

**Rule:** Never use `customerEmail` or any request body field for authorization. Always check the authenticated session via `auth()`.

**Why:** The Stripe checkout route originally had `isAdminBypass = customerEmail === ADMIN_EMAIL`. Anyone could POST with the admin email to get privileged pricing ($1/design, no MOQ). Fixed to check `authSession?.user?.email` instead.

**How to apply:** For admin/internal-user checks in API routes: `const session = await auth(); if (!isAdmin(session?.user?.email)) return new Response(null, { status: 401 })`. See [[free-admin-checkout]] for the current admin bypass pattern.

## $100/Month Cost Ceiling

**Rule:** A global monthly cost ceiling of $100 USD caps total OpenAI API spend across all users. As of March 2026, this allows ~660 generations/month at ~$0.15/generation.

**Why:** The ceiling was raised from $2 (dev safety net, ~13 generations) to $100 for production traffic. It's a global aggregate across guests + authenticated + Shopify storefront, summing `apiUsage.costUsd` since the 1st of the month, cached for 5 minutes. It's a safety net, not a precise meter.

**How to apply:** `MONTHLY_COST_CEILING_USD` in `apps/web/src/lib/server/rate-limit.ts`. Per-user quotas are separate: guests 5/month, auth users 100/month, Shopify customers 100/month. The ceiling is the last line of defense if per-user quotas are bypassed or a bug causes runaway generation.

## Sources

- Memory: `feedback_stripe_webhook_www.md`, `feedback_nextauth_url_vercel.md`, `feedback_auth_gate_not_body_email.md`, `project_cost_ceiling_bump.md`
- Related: [[stripe-checkout]], [[order-pipeline-hardening]], [[free-admin-checkout]]
