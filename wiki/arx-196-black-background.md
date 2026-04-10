---
type: war-story
title: "ARX-196: Black Background in Generated Images"
date: 2026-04-01
ticket: ARX-196
severity: high
tags: [image-pipeline, openai, alpha-channel, bria, sentry]
---

# ARX-196: Black Background in Generated Images

## Symptoms

A customer (Carter's) received a hat image with a solid black background instead of transparency. Non-deterministic — most images were fine, but some came back opaque. The bug was customer-facing and undermined trust in the product.

## Investigation

An agent team (3 investigators, debug pattern) was deployed. The investigation started from `ensureAlpha()` in `openai.ts` — the single function responsible for guaranteeing transparent backgrounds on every generated image.

**Key Sentry discovery:** Querying for `function: ensureAlpha, fallback: checkerboardOnly` events returned zero results in 30 days. This meant BRIA (Tier 2 of [[image-generation-pipeline]] alpha processing) was *never being called* — Tier 1 was always reporting "alpha found" and short-circuiting. That pointed directly to a false positive in the checkerboard detector.

## Root Cause

Four independent mechanisms, any one of which could produce a black background. All four were active simultaneously.

### RC#1: Detection Misclassification (primary cause)

`hasSignificantAlpha()` in `checkerboard-to-alpha.ts` used overly sensitive thresholds: alpha < 250 counted as "transparent", ratio > 5% triggered the short-circuit. OpenAI anti-aliased edge pixels (alpha ~200-249) on dark backgrounds were enough to exceed the 5% ratio — so `ensureAlpha()` concluded "this image already has transparency" and skipped BRIA entirely.

**Fix:** Tightened to alpha < 128 and ratio > 15%. Anti-aliasing artifacts no longer register as meaningful alpha.

### RC#2: Silent BRIA Fallback

When BRIA/Replicate threw an error, the `ensureAlpha()` catch block silently returned the original (black-background) image. No Sentry capture, no retry.

**Fix:** Added single retry with 2s delay. Persistent failure captures both errors to Sentry.

### RC#3: Logo Flatten Dark Background Bias

`flattenLogoTransparency()` in `image.ts` detected light/white logos and composited them onto `rgb(45,45,45)` before sending to OpenAI as a reference image. This dark-background logo biased OpenAI toward generating hats on dark backgrounds in the first place.

**Fix:** Deleted `flattenLogoTransparency()` entirely (40 lines). OpenAI handles transparent PNGs natively — the preprocessing was unnecessary and actively harmful.

### RC#4: Edit Step Unprotected

`editImageViaResponses()` (the gpt-5.2 responses API path) was the *one* generation path that never called `ensureAlpha()`. Compounding this, it used `output_format: "webp"` — a format that does not support alpha channels — so the `background: "auto"` parameter was meaningless.

**Fix:** Switched output to PNG, added `ensureAlpha()` call before return, updated mimeType.

## Fix

Two commits on `dev`:

- **`d7b2cd9`** — RC#1 (threshold tightening), RC#2 (BRIA retry), RC#3 (delete flattenLogoTransparency)
- **`0708043`** — RC#4 (edit step: PNG output + ensureAlpha wiring)

18 tests passing across both suites, including ARX-196 regression tests.

### Files Changed

- `apps/web/src/lib/server/checkerboard-to-alpha.ts` — threshold tightening
- `apps/web/src/lib/services/openai.ts` — BRIA retry + edit step ensureAlpha + PNG output
- `apps/web/src/app/actions/image.ts` — removed flattenLogoTransparency

## Lesson

**Four independent failures compounding is the norm for "intermittent" image bugs.** Each root cause alone might produce the bug only sometimes — detection sensitivity depends on edge pixel count, BRIA failures are transient, logo bias is probabilistic, and the edit step is only one of several paths. When investigating non-deterministic visual bugs, assume multiple causes until proven otherwise.

Specific takeaways:

- **Sentry is the discriminator.** The zero-event query for `checkerboardOnly` fallback immediately identified that BRIA was never being invoked — this was the fastest path to RC#1.
- **Preprocessing can bias generative output.** Flattening a logo onto a dark background didn't just affect the logo — it changed what OpenAI generated around it. Avoid adding opaque backgrounds to reference images.
- **webp cannot carry alpha.** Always use PNG for images that need transparency.
- **Every new generation path must wire through `ensureAlpha()`.** The edit step was added later and missed. This is now in [[image-pipeline-patterns]] as a hard rule.
- **Don't restore `hardenAlpha` to fix detection.** The fix is tighter thresholds, not binary alpha snapping (which causes stairstepping). See [[image-pipeline-patterns]].

## Sources

- Claude Code memory: `project_arx196_black_bg_investigation.md`
- Claude Code memory: `feedback_hardenAlpha_removal.md`
