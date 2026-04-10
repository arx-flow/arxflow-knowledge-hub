---
type: integration
title: "Image Generation Pipeline"
tags: [image-pipeline, openai, blob-storage, vercel]
status: production
last_verified: 2026-04-10
---

# Image Generation Pipeline

## Overview

ArxFlow generates custom hat images through a multi-stage OpenAI pipeline. Every stage uses `gpt-image-1.5` via `apps/web/src/lib/services/openai.ts`. Images flow through four sequential stages, each building on the previous output, with a three-tier alpha processing system ensuring transparent backgrounds throughout.

## Architecture

### Stage 1: Base (Material + Structure)

Two paths, checked in order:

1. **Prerendered fallback** — checks `/public/prerendered/{construction}/{material}.png` for a pre-built base. As of April 2026, 81 rope hat images were regenerated via the [[autoresearch-framework]] batch pipeline.
2. **AI generation** — `generateBaseHatFromStructure()` calls OpenAI with `background: "auto"` when no prerendered image exists.

Prerendered images use a completely separate background removal pipeline (chromakey green + flood-fill + `hardenAlpha`). See [[image-pipeline-patterns]] for the hard rule about never mixing these pipelines.

### Stage 2: Embellishment

Applies surface decoration (flat embroidery, puff embroidery, chenille, patches, etc.). Two sub-strategies by embellishment category:

- **Surface types** (embroidery, chenille): use reference images from `/public/references/` to show OpenAI the target texture.
- **Patch types**: use alpha masks from `/public/masks/` to define placement boundaries.

These reference/mask assets live in `outputFileTracingExcludes` directories and must be loaded via `readPublicAsset()` — see [[image-pipeline-patterns]].

### Stage 3: Color

Two modes:

- **Manual** — user picks a hex color, single generation call.
- **Smart** — generates 6 AI color variations in one batch. Quota system counts the batch as 1 generation (see ARX-145 quota batch fix).

API params: `quality: "medium"`, `fidelity: "high"` (learned from [[autoresearch-framework]] — `quality: "high"` causes more color drift).

### Stage 4: Edit (Freeform)

Natural language editing via `editImageViaResponses()` using the gpt-5.2 responses API. User types a text instruction, OpenAI modifies the image.

As of April 2026, this path outputs PNG (previously webp, which broke alpha — see [[arx-196-black-background]]).

## Three-Tier Alpha Processing

Every AI-generated image passes through `ensureAlpha()` in `openai.ts` to guarantee a transparent background. The tiers execute in order, short-circuiting on success:

### Tier 1: Checkerboard Detection

`hasSignificantAlpha()` in `checkerboard-to-alpha.ts` scans the image for existing transparency. If sufficient alpha is found (alpha < 128, ratio > 15%), the image already has a transparent background — skip to return.

These thresholds were tightened in [[arx-196-black-background]] (previously alpha < 250, ratio > 5%, which false-positived on anti-aliased edge pixels).

### Tier 2: BRIA Neural Background Removal

If Tier 1 finds no meaningful alpha, `ensureAlpha()` calls BRIA RMBG 2.0 (via Replicate) for neural background removal. BRIA produces 256-level alpha mattes using BiRefNet architecture.

Includes a single retry with 2s delay for transient Replicate errors. Both attempts are captured to Sentry on persistent failure. Before the [[arx-196-black-background]] fix, failures silently returned the original (opaque) image.

### Tier 3: (absent — original returned)

If BRIA also fails after retry, the original image is returned. This is a degraded state, captured to Sentry.

### hardenAlpha — Prerendered Only

`hardenAlpha(threshold=128)` snaps semi-transparent alpha to binary (0 or 255). It is **only** used in the prerendered/batch chromakey pipeline, **never** in the live pipeline. It was removed from `ensureAlpha()` during the [[autoresearch-framework]] work because it caused visible stairstepping on curved hat edges. See [[image-pipeline-patterns]] for this rule.

## Key Files

| File | Role |
|------|------|
| `apps/web/src/lib/services/openai.ts` | All OpenAI calls, `ensureAlpha()`, BRIA integration |
| `apps/web/src/lib/server/checkerboard-to-alpha.ts` | `hasSignificantAlpha()`, checkerboard detection |
| `apps/web/src/app/actions/image.ts` | Server actions orchestrating the pipeline stages |
| `apps/web/src/lib/server/read-public-asset.ts` | `readPublicAsset()` for Vercel CDN fallback |
| `scripts/autoresearch/` | Batch generation and autoresearch experiment harness |

## Constraints

- All generation paths must wire through `ensureAlpha()` — the edit step was missed until [[arx-196-black-background]].
- Never use `quality: "high"` for color-sensitive steps (causes drift).
- Never use webp output format for images needing transparency (webp drops alpha).
- Asset files in `outputFileTracingExcludes` dirs are not on the Vercel function filesystem — use `readPublicAsset()`.
- Prerendered images must never reach the order pipeline — see [[image-pipeline-patterns]].

## History

- **2026-03-17**: Migrated from `<img>` to `next/image`, discovered AVIF quality regression.
- **2026-03-26**: Order validation incident — prerendered images leaked into orders.
- **2026-03-30**: Autoresearch completed — 81 rope images regenerated, `hardenAlpha` removed from live pipeline.
- **2026-04-01**: [[arx-196-black-background]] — four root causes fixed, all generation paths now wired through `ensureAlpha()`.
- **2026-04-03**: `readPublicAsset()` created after production outage (embellishment generation broken by `outputFileTracingExcludes`).

## Sources

- Claude Code memory files: `feedback_hardenAlpha_removal.md`, `feedback_chromakey_bg_removal.md`, `project_arx196_black_bg_investigation.md`, `project_autoresearch_rope.md`, `project_readpublicasset_utility.md`
- ArxFlow `CLAUDE.md` — Image Generation Pipeline section
