---
type: research
title: "Backend Migration Spike -- GraphQL Gateway + Python Image Service"
date: 2026-03-21
status: complete
outcome: shelved
tags: [image-pipeline, deployment, performance]
---

# Backend Migration Spike -- GraphQL Gateway + Python Image Service

## Question

Should ArxFlow's ~3,930 lines of backend logic embedded in the Next.js web app be extracted into a GraphQL gateway and a dedicated Python image processing service?

## Approach

4-teammate research agent team (api-analyst, image-pipeline-analyst, data-auth-analyst, infra-researcher) producing a spec document, not code.

### Proposed Architecture

**Tier 1: GraphQL Gateway** (TypeScript/Node.js)
- Unified API replacing Server Actions + Shopify REST routes
- Owns business logic: auth, quotas, cost tracking
- Single entry point for both the web app and Shopify storefront

**Tier 2: Python Image Processing Service**
- Dedicated stateless worker for OpenAI generation, mask stamping, BG removal, alpha processing
- No DB access -- pure image transformation
- Enables Python ML ecosystem: rembg, SAM, Real-ESRGAN

### Why Consider This

- Dual API surface (Server Actions + REST) creates maintenance burden
- Can't independently scale image processing (tied to Next.js serverless functions)
- Python ML ecosystem needed for future image processing improvements
- ~3,930 lines of backend logic with no separation of concerns

## Findings

The spike produced `specs/backend-migration-spec.md` as a research document. Key architecture decision: GQL gateway owns business logic, Python service is a pure stateless image worker with no DB access.

## Outcome

Shelved. The spike confirmed the architecture is viable but the current scale doesn't justify the migration cost. Server Actions work fine for the current traffic level. The Python ML ecosystem advantage is real but not urgent -- current image pipeline uses OpenAI API calls, not local model inference.

This becomes relevant when:
- Traffic requires independent scaling of image processing
- Local model inference (rembg, SAM, Real-ESRGAN) becomes a production requirement
- A third client (mobile app, partner API) needs backend access beyond web app and Shopify

## Open Questions

- Would a simpler extraction (just the Python image worker, no GQL gateway) give 80% of the benefit at 20% of the cost?
- The [[product-agnostic-spike]] suggests multiple product types -- does that change the calculus for a unified API layer?

## Sources

- Memory: `project_backend_migration_spike.md`
- Spec: `specs/backend-migration-spike-agent-team.md`
