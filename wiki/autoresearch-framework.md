---
type: research
title: "Autoresearch Framework"
date: 2026-03-30
status: complete
outcome: adopted
tags: [image-pipeline, openai, autoresearch, testing]
---

# Autoresearch Framework

## Question

Can automated prompt/parameter optimization measurably improve prerendered hat image quality? Specifically: can we systematically find the best OpenAI API settings, prompt phrasing, and post-processing for rope hat generation — and can we trust the automated scores?

## Approach

Adapted the 3-file pattern from karpathy/autoresearch:

- **`config.ts`** — agent edits this between runs (prompt text, API params, post-processing settings)
- **`evaluate.ts`** — read-only scoring harness (never modified by the agent)
- **`program.md`** — human-authored instructions for the agent

The agent iterates: change config, generate image, score, analyze, repeat.

### Scoring System

Composite score weighted by two criteria:

- **Color match (70%)** — CIEDE2000 perceptual color distance between generated image and reference
- **Rope presence (30%)** — pixel difference in the seam region between base and generated image (more difference = more visible rope)

### Mask-from-Base Architecture

The core insight that made everything else work: extract the alpha channel from the base (non-rope) hat PNG, then stamp it onto the generated rope image. This eliminates the background removal problem entirely.

Old pipeline had chromakey/BRIA/SAM2 strategies that all produced inconsistent results — feathering, green residue, lost shadows. The cookie-cutter mask guarantees edges, shadows, and silhouette match by construction. As of April 2026, 81 standalone masks are stored at `public/masks/prerendered/`.

## Findings

### 17 experiments, 81.24 to 90.11 composite score

Key parameter discoveries:

| Parameter | Finding |
|-----------|---------|
| `background` | `"auto"` is best. `"transparent"` scored highest (90.11) but produced washed-out images — see [[image-pipeline-patterns]] on pixel metrics lying. |
| `maskDilationPx` | 2px is the sweet spot. 0 clips rope at edges, 3+ regresses. |
| `quality` | `"medium"` outperforms `"high"` (less color drift). Pair with `fidelity: "high"`. |
| Prompt style | Condensed 3-line PRESERVATION block outperforms verbose 10-rule constraint lists. |
| Color prefix | Marginal improvement from color preservation prompt prefix. |
| Base images | Carter's base images (50% partial alpha) solved all remaining edge quality issues. |

### Edge Anti-Aliasing (4 attempts, 1 success)

Surgical boundary-pixel method was the only approach that worked. The failures are documented here to prevent re-investigation:

1. `sharp .blur(1.2)` on entire alpha — not enough smoothing
2. `sharp .blur(2.5)` on entire alpha — destroys interior (ghost hat)
3. Blur + snap thresholds — still corrupts at higher blur values
4. **Working:** count transparent neighbors per boundary pixel, set `alpha = max(32, 255 - neighbors * 64)`

The working approach is surgical — it only modifies pixels on the alpha boundary, leaving interior alpha untouched.

### Live Pipeline Side Effect

The autoresearch work revealed that `hardenAlpha()` in the live `ensureAlpha()` function was causing stairstepped/pixelated edges on all AI-generated images (not just prerendered). It was removed in commit `def1700` on dev. This removal later became relevant to [[arx-196-black-background]] investigation.

## Outcome

**Adopted.** Results deployed to production:

- All 81 rope images regenerated with winning config via `batch-generate.ts` (4x concurrency)
- Carter's base images (smooth 50% partial alpha) replaced old binary-alpha bases
- 81 standalone masks generated at `public/masks/prerendered/`
- `hardenAlpha` removed from live pipeline `ensureAlpha()`
- No rope prompt pipeline changes needed — rope toggle uses pre-rendered images directly

### Embellishment Expansion (ARX-190)

The framework was designed for reuse across embellishment types. Per-type autoresearch planned with shared baseline (API params, prompt style, 3-file architecture) and type-specific scoring criteria:

- Flat embroidery: thread texture visibility + color match
- Puff embroidery: dimensional shadow/relief presence
- Chenille: pile texture fidelity
- Patch types: edge sharpness + background separation

Budget estimate: ~$37/type for 50 iterations, whole catalog under $500. Execution order: worst current output or highest usage first. Learnings transfer — first type ~50 iterations, later types ~20.

## Open Questions

- **Evaluation is the real risk.** Pixel metrics produced a false winner (90.11 score, terrible image). Vision LLM scoring (GPT-4o with rubric) was identified as the solution but not yet implemented in the harness. Any future autoresearch run must include vision-based final validation — see [[image-pipeline-patterns]].
- **Dilation hybrid approach.** 2px dilation handles most cases, but rope protruding past the mask boundary needs a different strategy. Not yet addressed.
- **Embellishment autoresearch (ARX-190) not yet started** as of April 2026.

## Sources

- Claude Code memories: `project_autoresearch_rope.md`, `project_arx190_embellishment_autoresearch.md`, `feedback_pixel_metrics_lie.md`
- [[image-pipeline-patterns]], [[image-generation-pipeline]]
