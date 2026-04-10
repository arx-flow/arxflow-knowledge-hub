---
type: index
title: "Wiki Index"
---

# ArxFlow Knowledge Hub — Index

## Decisions

- [[wizard-navigation]] — Forward-only wizard with Create/Refine chunks, generation gate, single-path merge (active)
- [[mobile-layout-evolution]] — Bottom-sheet drawer replaced with inline stacked layout after user testing (active)
- [[color-step-redesign]] — Palette bar with segmented tabs replacing accordion color picker (active)
- [[edit-chat-interface]] — Chat-based edit step with inline thumbnails, version preview/restore, draft persistence (active)
- [[shopify-theme-extension-overhaul]] — Remove native fallback, migrate to app embed + CTA block (active)
- [[shopify-jwt-auth]] — JWT via app proxy replaces popup OAuth and unsigned DOM identity (active)
- [[order-page-redesign]] — Editable qty, quick picks, purpose-built showcase+form layout, condensed timeline (active)
- [[admin-dashboard]] — Orders, gallery, business metrics, multi-admin auth (active)
- [[free-admin-checkout]] — $0 Stripe bypass for admin testing, auth-gated, await fulfillment (active)
- [[agent-team-skill-evolution]] — Command→skill migration, boilerplate extraction, ~10→4min optimization (active)
- [[amplitude-overhaul]] — 41→11 event consolidation, Amplitude dashboard built (active)

## War Stories

- [[arx-196-black-background]] — Four compounding root causes for black backgrounds in hat images (high, ARX-196)
- [[order-pipeline-hardening]] — Webhook 200 on failure = lost payments; state machine + retry + alerting (critical)
- [[image-persistence-arx-210]] — Blob cleanup deletes order images after 7 days (high, ARX-210)

## Patterns

- [[ui-patterns]] — 13 UI rules: container/presentational, dual-render, border-not-ring, shared overlays, CSS cascade
- [[shopify-embed-patterns]] — Overlay body.appendChild, deferred init, inline onclick, deploy checklist
- [[image-pipeline-patterns]] — No AVIF, no prerendered in orders, readPublicAsset, hardenAlpha scope, pixel metrics lie
- [[checkout-ui-patterns]] — Purpose-built layouts, design density, form width, timeline simplicity, safe area padding
- [[stripe-production-gotchas]] — Webhook www domain, NEXTAUTH_URL, auth gate not body email, cost ceiling
- [[ci-quality-patterns]] — ESLint import sort, PostToolUse hook, Storybook mock sync, 4-path test mandate, Sentry sampling, Prisma mock ripple, no fire-and-forget
- [[agent-team-patterns]] — Natural language tool invocation, prompt brevity, sequential pipelines, worktree constraints, contract validation, type cascade, scout phase

## Integrations

- [[shopify-theme-extension]] — Iframe overlay shell on Shopify storefronts (production)
- [[stripe-checkout]] — Payment processing, deposit options, webhook handling (production)
- [[image-generation-pipeline]] — OpenAI gpt-image-1.5 four-stage pipeline with three-tier alpha processing (production)
- [[design-system]] — Semantic token layer, consolidated docs, AI skill enforcer with taste rules (production)
- [[dev-infrastructure]] — Git worktrees, Neon dev branch, Beads task tracker, asset loading migration (production)

## Research

- [[hat-atom-model]] — First-principles hat decomposition: 6 silhouette + 9 surface atoms, visual anchors over text (complete)
- [[wireframe-generator]] — 3D parametric hat tool with Three.js, 14 atoms, adversarial audit (complete, fixes pending)
- [[autoresearch-framework]] — Automated prompt/parameter optimization, mask-from-base, 81→90 scoring (adopted)
- [[product-agnostic-spike]] — Multi-product platform architecture: 75% already generic, hybrid config approach (shelved)
- [[backend-migration-spike]] — GraphQL gateway + Python image service extraction (shelved)
- [[shopify-cart-checkout-research]] — Cart-add via postMessage, payment phasing strategy (partial-adopt)
- [[shopify-integration-improvements-research]] — App proxy JWT adopted, full-page SPA shelved (partial-adopt)

## Domain

*No domain pages yet — hat customization specifics to be added as sources are ingested.*

## Sources

*No raw sources ingested yet.*

## Syntheses

- [[image-tech-debt]] — 11 Linear issues: openai.ts dedup, observability, Blob cleanup, asset resolution
