---
type: research
title: "Wireframe Generator -- 3D Parametric Hat Tool"
date: 2026-04-08
status: active
outcome: partial-adopt
tags: [hat-model, domain-design, image-pipeline]
---

# Wireframe Generator -- 3D Parametric Hat Tool

## Question

The [[hat-atom-model]] showed that parametric atoms (crown height, brim curvature) can't be controlled via text prompts. Can a 3D parametric tool generate visual skeleton references that anchor these atoms for the image generation API?

## Approach

Built an internal admin-only Three.js wireframe generator at `/wireframe` on branch `feat/wireframe-generator` (worktree: `arxflow-wireframe`). Procedural geometry from 14 atomic parameters. 4-teammate agent team (geometry, viewport, controls, page).

### Technical Design

- **Procedural geometry** (lathe + panel segmentation), not deformable mesh
- 12 MVP atoms: 8 silhouette (S1-S8) + 4 topology (T1-T4). V2 would add T5 gravity + T6 stiffness
- Three.js + `@react-three/fiber` + drei, code-split via `next/dynamic` with `ssr: false`
- Super-ellipse profile `r = R(1 - t^n)^(1/n)`, custom BufferGeometry for deformations
- Admin-only (ADMIN_EMAIL pattern from `/experiment`)
- localStorage persistence, no DB
- 11 HatConstruction presets as starting points
- PNG export with transparent bg at 2x resolution

### Controls

Crown (height, radius, roundness), Physics (slouch, front stiffness, oval), Panels (count, bulge, seam offset, snapback), Visor (length, curve, tilt, span). 6 presets + camera presets.

## Findings

### Implementation: 14 files, 1,147 lines

Built by 4-teammate agent team with exclusive file ownership (geometry, viewport, controls, page).

### Adversarial Audit

Before merging, an adversarial audit found significant issues:

**Critical (6 -- stop-ship):**
- G1: Back gap phiStart math inverted (seam at FRONT not back)
- G2: Visor offset rBottom too far forward (attachment edge floats)
- G3: Visor absarc draws bottom semicircle not top (interior crease)
- R1: BufferGeometry never disposed on atom change (GPU memory leak)
- R2: Materials never disposed on unmount
- C1: loadAtoms() no range/type validation on localStorage values

**High (11):**
- G4-G6: Seam lines through back gap, unclamped crown bulge, degenerate apex normals
- R3-R6: No debounce on drag, export race condition (WebGL2/Safari), export error handling, camera polar angle flip
- C2-C4: Debounce cleanup, IEEE 754 float exposure, JSON equality for reset
- T1-T2: Zero geometry math tests, preset values not validated against ATOM_RANGES

**Medium (11):** Various -- junctionAngle no-op, imperceptible maxBulge, no error boundary, no aria-labels, etc.

### Audit Correction Notes

The audit itself had false positives:
- G1 (phiStart math) was partially wrong -- seam clipping is the real fix
- G2 (visor offset) was false positive -- translate sequence is correct
- G3 (absarc clockwise=false) is the real visor bug
- Lesson: always re-derive Three.js geometry math from API docs before writing fix instructions

### Fix Team

3-teammate parallel fix team (geometry-fix, r3f-fix, controls-fix) with disjoint file ownership. Spec at `specs/wireframe-fixes-agent-team.md`.

## Outcome

Partial-adopt. The tool works as a proof-of-concept for parametric hat control. As of April 2026, the fix team spec exists but fixes have not yet been applied. The branch is not merged.

The tool validates the [[hat-atom-model]] insight that parametric atoms need visual references, not text descriptions. If merged and polished, it would serve as the reference image generator for the image pipeline's parametric control.

## Open Questions

- Is the wireframe tool worth polishing to production quality, or is it a research artifact?
- Could the PNG export feed directly into the image generation pipeline as a skeleton reference?
- 3D preview feasibility remains blocked by multi-view consistency (see [[hat-atom-model]] on AI stochasticity)

## Sources

- Memory: `project_wireframe_generator.md`
- Memory: `project_wireframe_audit.md`
- Memory: `project_wireframe_fix_prompt.md`
- Spec: `specs/hat-wireframe-generator-prd.md`
- Spec: `specs/wireframe-agent-team.md`
- Spec: `specs/wireframe-fixes-agent-team.md`
