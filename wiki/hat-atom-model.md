---
type: research
title: "Hat Atom Model -- First Principles"
date: 2026-04-08
status: complete
outcome: partial-adopt
tags: [hat-model, domain-design, image-pipeline, openai]
---

# Hat Atom Model -- First Principles

## Question

How should hat customization options be modeled for reliable AI image generation? The current approach uses text labels ("fedora", "cowboy hat") which hallucinate. What's the correct abstraction?

## Approach

First-principles derivation from physics, followed by empirical A/B testing against `gpt-image-1.5`.

## Findings

### The Axiom

**You cannot generate what you cannot specify.** Text labels hallucinate. Visual anchors don't.

Models hallucinate when given hat type names because words are lossy pointers into probability distributions. The prerendered library, reference images, and masks bypass the model's broken semantic map. They ARE the specification.

### Two Physical Primitives

1. **Geometry** -- 3D form (silhouette, proportions, structure)
2. **Surface** -- material properties at every point (color, texture, reflectance, finish)

Everything else (material, color, decoration, finish) describes surface properties at different regions of the geometry. Decoration is a child object with its own geometry + surface, not an independent axis.

Atoms are coupled: leather changes form (drapes), straw changes finish (rigid). The prompt compiler needs a constraint propagation graph with interaction terms, not concatenation of independent values.

### Design Principle: Make Illegal States Unrepresentable

Every atom value = a key into a visual anchor (image/mask/preset). No anchor -> value doesn't exist -> can't select -> can't generate wrong. Text fallback = hallucination hole = customer trust break. Zero tolerance.

### Atom Classification

**Tier 1 -- Silhouette Atoms (6)** -- change the outline:

| # | Atom | Values |
|---|------|--------|
| 1 | Panel count | 5-panel (seamless front) vs 6-panel (center seam) |
| 2 | Structured vs unstructured | Buckram or not -- single biggest visual differentiator |
| 3 | Profile (crown height) | Low / mid / high |
| 4 | Brim curvature | Flat / pre-curved / slight curve |
| 5 | Back panel material | Solid vs mesh (trucker) |
| 6 | Closure type | Snapback / strapback / fitted / stretch-fit |

**Tier 2 -- Surface Atoms (9)** -- fill the shape:

| # | Atom | Detail |
|---|------|--------|
| 1 | Fabric | Cotton twill, corduroy, denim, foam+mesh, polyester, wool, chambray, heather, ripstop, jersey, garment-washed |
| 2 | Color + distribution | Value, solid/gradient/two-tone/pattern |
| 3 | Brim edge treatment | Frayed / binding / flip / raw / side inserts |
| 4 | Rope | Braided cord at crown-brim junction, present or absent |
| 5 | Visor stitching | Tonal vs contrast, 2-ply |
| 6 | Sandwich | Contrasting color layer at brim edge |
| 7 | Eyelets | Metal grommets vs sewn vs absent |
| 8 | Button | Contrast vs tonal at crown apex |
| 9 | Underbrim color | Green / gray / black / matching |

**Tier 3** -- internal/invisible parts (buckram insert, sweatband, liner, size tag). Effects captured by Tier 1/2 atoms.

**Styles = Presets**, not independent atoms. "Dad hat" = unstructured + low-profile + curved brim + 6-panel + strapback. Styles encode the constraint graph -- valid atom combinations and coupling rules (e.g., high profile requires structured).

Total: ~15 visual atoms. Finite combinatorial space.

### Prompt A/B Testing Results (April 2026)

Tested against `gpt-image-1.5` with a Chilifest trucker hat ground truth.

**Controllable via text (categorical atoms):** panel count (5/6), brim curve (flat/curved), back panel (solid/mesh), front mesh (yes/no).

**NOT controllable via text (parametric atoms):** Crown height -- 3 different prompts (3"/4"/5") produced identical output.

**Key findings:**
- Material references > property descriptions ("like athletic jersey" >> "1mm holes, semi-opaque")
- Archetype entanglement: 6-panel -> structured, 5-panel -> unstructured, curved brim -> dad-cap
- Product photography framing >> technical/diagram framing on `gpt-image-1.5`
- Parametric atoms need visual skeleton references, not text descriptions

### 49-Atom Decomposition (7 Molecules)

Full decomposition into dependency chain: Silhouette (8) -> Surface Topology (6) -> Material Read (6) -> Color Accuracy (6) -> Construction Evidence (11) -> Lighting (6) -> Angle & Context (6). Strict dependency chain.

### Architecture (Bottom-Up)

```
Visual anchor library (prerendered images, masks, references)
  -> Atom schema (keys into library + coupling graph)
    -> Prompt compiler (visual-first model instructions)
      -> Image generation (max constraint, min freedom)
        -> UI (select atoms or upload reference -> vision model extracts atoms)
          -> Order pipeline (atoms -> manufacturing spec)
```

### The Empirical Flywheel

1. Photograph a real hat
2. Try to reproduce via image generation
3. Every divergence = missing atom
4. Add atom to schema, repeat
5. Eventually: fine-tune a model on accumulated data

## Outcome

Partial-adopt. The atom classification informs the [[wireframe-generator]] and image pipeline architecture. The parametric atoms that text can't control led directly to the 3D wireframe tool as a visual reference generator. The categorical/parametric split is the key operational insight.

The full 49-atom model is reference material -- too granular for the current wizard UI but valuable for future prompt engineering.

## Open Questions

- How to handle atom coupling in the prompt compiler (constraint propagation graph)?
- When will models support parametric control without visual references?
- Controlled ambiguity (lock silhouette + primary color, leave texture loose) -- where's the optimal line?

## Sources

- Memory: `research_hat_atom_model.md`
- Memory: `research_hat_atom_classification.md`
- Memory: `project_hat_atom_testing.md`
- Sources: OTTO CAP, Outdoor Cap Co., BuckWholesale, Tenth Street Hats, MaggieFrames, NW Custom Apparel
