---
type: war-story
title: "Image Persistence — Blob Cleanup Deleting Order Images"
date: 2026-04-10
ticket: ARX-210
severity: high
tags: [blob-storage, order-pipeline, image-pipeline, admin]
---

# Image Persistence — Blob Cleanup Deleting Order Images

## Symptoms

Grey boxes in the [[admin-dashboard]] gallery. Images that were visible when orders were placed became 404s approximately 7 days later. The admin gallery and order detail panel showed broken image placeholders.

## Investigation

Traced the data flow:

1. `storeGeneratedImage()` in `actions/image.ts` uploads the generated image to Vercel Blob storage under the `generated/` prefix, then **discards the base64 data** — only the blob URL is retained.
2. `Order.hats` JSON stores only the blob URL (no base64 fallback).
3. `api/cron/cleanup-blobs/route.ts` runs on a schedule and deletes blobs under `generated/` that are older than 7 days.

Once the cron fires, the only copy of the image (the blob) is gone. The DB record points to a dead URL.

## Root Cause

The image storage pipeline was designed for ephemeral preview images, not permanent order assets. When orders were added to the system, they reused the same blob URLs without establishing a permanent storage path. The cleanup cron predates the order pipeline and was never updated to exclude order-associated images.

## Fix

Fix plan documented in `specs/image-persistence-admin-actions-agent-team.md`. Branch: `feature/arx-210-image-persistence`. As of April 10, 2026, **not yet implemented** — spec and agent team prompt are ready.

Three layers:
1. **Always return base64** from `storeGeneratedImage()` — callers that need permanence can store it
2. **`ensureBase64()` at order creation** — the Stripe checkout route and inquiry path capture base64 into the order record before the blob can be cleaned up
3. **Backfill endpoint** for existing orders with dead blob URLs (recovery for already-affected orders)

Additionally, the spec includes admin order actions (retry fulfillment, resolve status, resend emails) for the `OrderDetailPanel`.

## Lesson

**Ephemeral storage and permanent records must use separate paths.** The blob store is a cache with a TTL — it's the wrong place to store the only copy of a business-critical asset. When adding a permanent use case (orders) to a system built for ephemeral use (previews), audit the lifecycle of every asset the new path depends on.

**Backfill is a separate problem from prevention.** The fix has two halves: stop losing new images (layers 1-2) and recover already-lost images (layer 3). Layer 3 may not be possible if the base64 was never persisted anywhere — those images are gone.

See also: [[admin-dashboard]], [[stripe-checkout]]

## Sources

- Memory: `project_image_persistence_arx210.md`
- Linear: ARX-210
- Spec: `specs/image-persistence-admin-actions-agent-team.md`
