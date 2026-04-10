---
type: pattern
title: "Image Pipeline Hard Rules"
tags: [image-pipeline, openai, next-image, vercel, quality]
confidence: proven
---

# Image Pipeline Hard Rules

Consolidated rules extracted from production incidents, autoresearch experiments, and debugging sessions across the [[image-generation-pipeline]].

## Never Use AVIF for AI-Generated Images

**Rule:** Configure `next.config.ts` with WebP only — no AVIF in the formats list. Set `quality={100}` on `next/image` for AI-generated content.

**Why:** AVIF is aggressively lossy and softens fine textures. Combined with `next/image`'s default quality of 75%, AI-generated 1024x1024 hat PNGs re-encoded through AVIF produce visible softness/blur, especially on Retina displays. The default settings are fine for photographs but destructive for synthetic images with fine detail. Discovered during the March 2026 `<img>` to `next/image` migration.

**How to apply:** When adding `next/image` to any project with AI-generated imagery, check `next.config.ts` for `formats: ['image/avif', ...]` and remove AVIF. Explicitly set `quality={100}` on the component.

## Never Allow Prerendered Images Into Orders

**Rule:** Validate that order mockup images are AI-generated, not prerendered base assets. Block `/prerendered/` URLs at both client (`goToOrder()` checks `isDraftPrerenderedOnly`) and server (`submitOrder()` rejects prerendered URLs).

**Why:** Production incident (2026-03-26) — a customer received an order confirmation with a blank hat. The `bestAvailableImage` fallback chain silently degraded to a plain prerendered hat. `resolveImageBuffer()` used `console.warn` (invisible in production), and null attachments were silently filtered from the email.

**How to apply:** When touching order submission or image resolution code, verify both guards exist. Never use `console.warn` for order pipeline failures — use Sentry breadcrumbs/captures. When filtering null values from arrays in critical paths (email attachments, PDF images), log the count of dropped items.

## Never Use Raw fs.readFile on Excluded Assets

**Rule:** Always use `readPublicAsset()` from `@/lib/server/read-public-asset` instead of `fs.readFile`/`fs.access` for any server-side read from `public/`.

**Why:** `outputFileTracingExcludes` in `next.config.ts` strips ~166MB of assets (prerendered, bases, masks, references, swatches) from the Vercel serverless function bundle to stay under the 250MB limit. The files are still served by the CDN — they just aren't on the function filesystem. `readPublicAsset()` tries filesystem first, falls back to self-fetch via `VERCEL_PROJECT_PRODUCTION_URL` or `VERCEL_URL`.

**How to apply:** Use `readPublicAsset(path)` for buffers, `getCdnBase()` for constructing URLs, `isOwnHost(hostname)` for SSRF allowlists. As of April 2026, the excluded directories are: `prerendered/**`, `prerendered-preview/**`, `bases/**`, `masks/*.png`, `masks/color/**`, `references/**`, `swatches/**`. Note: `masks/silhouettes/**` and `masks/prerendered/**` are intentionally kept for runtime alpha stamping.

Files currently using `readPublicAsset()`: `image.ts`, `order.ts`, `pdf-generator.ts`, `experiment/actions.ts`.

## hardenAlpha Is Prerendered-Only

**Rule:** `hardenAlpha(threshold=128)` must never be used in the live AI pipeline. It belongs exclusively to the prerendered/batch chromakey pipeline.

**Why:** `hardenAlpha` snaps semi-transparent alpha to binary (0 or 255), causing visible stairstepping on curved hat edges. It was removed from `ensureAlpha()` during autoresearch (2026-03-30). Without it, partial alpha from OpenAI anti-aliasing can false-positive `hasSignificantAlpha()` — the fix is tighter detection thresholds (alpha < 128, ratio > 15%), not restoring `hardenAlpha`. See [[arx-196-black-background]] for the full investigation.

**How to apply:** The live pipeline uses `background: "auto"` + `hasSignificantAlpha()` + BRIA fallback. The prerendered pipeline uses `background: "opaque"` + chromakey green + two-pass flood-fill + `hardenAlpha`. Never cross-contaminate.

## Pixel Metrics Lie — Use Vision LLM or Human QA

**Rule:** Never trust automated pixel scoring (CIEDE2000, SSIM, coverage ratios) as the final quality judgment. Top candidates must be visually validated.

**Why:** In ARX-165 [[autoresearch-framework]], `background: "transparent"` scored 90.11 (highest composite) but produced washed-out, terrible-looking images. The metrics reported "colors close enough" and "rope present" but couldn't detect that the hat looked wrong. Luke caught it immediately on visual inspection.

**How to apply:** Use pixel metrics for the fast iteration loop (keep/discard). For the final selection, score top 3-5 candidates with a vision LLM (GPT-4o with a rubric) or human review. This applies to any autoresearch or batch optimization run.

## Chromakey for Prerendered, BRIA for Live

**Rule:** Two completely separate background removal strategies. Do not mix them.

| Concern | Prerendered Pipeline | Live Pipeline |
|---------|---------------------|--------------|
| Prompt | `"solid bright green (#00FF00) chromakey background"` | (no bg instruction) |
| API param | `background: "opaque"` | `background: "auto"` |
| Removal | Two-pass flood-fill + `hardenAlpha` | `hasSignificantAlpha()` + BRIA RMBG 2.0 |

**Why:** BRIA produces 256-level alpha mattes (BiRefNet architecture) which causes feathering on hard-edged objects. No threshold tuning fixes this — it's fundamental ambiguity in the neural network. Chromakey creates an unambiguous high-contrast boundary that flood-fill handles perfectly. But chromakey prompting affects hat appearance, so it's only viable for batch/prerendered images where appearance can be tuned offline.

**How to apply:** The flood-fill uses two passes: Pass 1 catches obvious green (`g > 30 && g > r*1.2 && g > b*1.2`), Pass 2 expands from removed pixels into adjacent shadow-green pixels (`g > r && g > b` — safe because contiguous only).

## Every Generation Path Must Wire Through ensureAlpha()

**Rule:** Any new function that generates or modifies images via OpenAI must call `ensureAlpha()` before returning the result.

**Why:** The edit step (`editImageViaResponses`) was added after the initial pipeline and was the one path that never called `ensureAlpha()`. This was [[arx-196-black-background]] Root Cause #4.

**How to apply:** When adding a new generation path, grep for `ensureAlpha` calls in `openai.ts` and confirm your new path is wired in. Also ensure output format is PNG (not webp — webp cannot carry alpha).

## Sources

- Claude Code memories: `feedback_next_image_quality.md`, `feedback_order_image_validation.md`, `feedback_vercel_asset_cdn_fallback.md`, `project_readpublicasset_utility.md`, `feedback_hardenAlpha_removal.md`, `feedback_chromakey_bg_removal.md`, `feedback_pixel_metrics_lie.md`
- [[arx-196-black-background]], [[autoresearch-framework]], [[image-generation-pipeline]]
