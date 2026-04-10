---
type: decision
title: "Admin Dashboard"
date: 2026-04-10
status: active
tags: [admin, order-pipeline, blob-storage, ux]
superseded_by: ""
---

# Admin Dashboard

## Context

No way to browse orders, download hat design assets for Concho's production team, view all generated designs, or understand unit economics. Everything required direct DB queries or asking Luke. Multiple people at Concho needed access (Carter, Jackson), but the original `ADMIN_EMAIL` was a single string.

## Decision

Built admin dashboard v2 at `/admin/*` with three pages, a shared auth-gated layout, and a multi-admin system.

**Pages:**
- `/admin` — 4 business metrics: conversion rate (designs -> orders), generations/order, cost/order, revenue
- `/admin/orders` — paginated table (8 columns), filters (status/channel/payment), search, Sheet detail panel, JSZip asset download
- `/admin/gallery` — unified feed merging `Order.hats` + `ShopifyDesign`, 4-column grid, lightbox, filters/search/sort

**Auth:** Shared layout guard in `/admin/layout.tsx` (consolidated from per-page checks). `ADMIN_EMAIL` refactored to `ADMIN_EMAILS` array with `isAdmin()` helper in `auth.ts`. As of April 2026: systems@arxflow.com, systems@conchousa.com, carter@conchousa.com, jackson@conchousa.com. The Stripe checkout admin bypass also uses `isAdmin()`.

**Architecture:** Desktop-only, no mobile responsiveness. No schema changes — all data from existing `Order`, `ShopifyDesign`, `ApiUsage` tables. Gallery merges sources in-memory (acceptable at current volume, capped at `take:500`). Only new dependency: `jszip` (dynamic import to avoid 300KB static bundle).

**Business metrics:** `uniqueDesignSessions` is a proxy using `ApiUsage` records where `operation` contains "Base" or "Material."

## Adversarial Review Findings

6-agent adversarial review found issues at three severity levels:

**Must fix (done):**
- `jszip` was a static import — 300KB added to initial bundle. Fixed: dynamic `import('jszip')`.
- Unbounded gallery DB queries. Fixed: `take:500` ceiling.
- Silent catch on malformed JSON in order hats. Fixed: Sentry capture.

**Gallery image bug:** `mimeType` was not preserved through the API -> client pipeline. The code hardcoded `image/png`, but actual images may be jpeg/webp. Download and lightbox showed broken/wrong content types. Fixed by propagating mimeType through the response.

**shadcn migration:** Custom filter buttons, detail panel, and other UI replaced with shadcn `ToggleGroup`, `Dialog`, etc. to stay consistent with the rest of the app.

**Also fixed:** `DialogContent` in `components/ui/dialog.tsx` had been customized to use `useLayout()` for glass styling — crashed on admin pages (no `LayoutProvider`). The glass value was identical across all layout modes, so the dynamic lookup was replaced with a hardcoded `'bg-card border-border'` literal. **Rule: never add context dependencies to shadcn components that aren't guaranteed app-wide.**

**Remaining:** `OrdersClient` at 613 lines needs further decomposition. Keyboard a11y on table rows. Some test gaps.

## Alternatives Considered

**Per-page auth guards** — Original implementation. Consolidating into a shared layout reduces duplication and prevents a new admin page from accidentally shipping without auth.

**Separate admin app** — Rejected. The data is in the same DB, the same Next.js app serves it, and traffic is minimal. No reason for a separate deployment.

## Consequences

- `isAdmin()` is now the single admin-check function. Adding a new admin means adding their email to `ADMIN_EMAILS` in `auth.ts`.
- Gallery images are subject to [[image-persistence-arx-210]] — blob cleanup deletes images after 7 days. Grey boxes in the gallery are the symptom.
- Dashboard metrics depend on `ApiUsage` table — changes to cost tracking or operation naming affect admin metrics.

## Sources

- Memory: `project_admin_dashboard_v2.md`, `project_admin_emails_refactor.md`, `feedback_dialog_layout_provider.md`
- Specs: `specs/admin-dashboard-prd.md`, `specs/admin-dashboard-agent-team.md`, `specs/admin-dashboard-fixes-agent-team.md`
