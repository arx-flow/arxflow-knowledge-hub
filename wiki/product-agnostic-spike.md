---
type: research
title: "Product-Agnostic Platform Spike"
date: 2026-04-03
status: complete
outcome: shelved
tags: [hat-model, domain-design, wizard]
ticket: ARX-201
---

# Product-Agnostic Platform Spike

## Question

Can ArxFlow generalize beyond hats to support any product type (shirts, speakers, coolers, kitchens) via a config-driven wizard system? What's the migration path?

## Approach

Evaluated three architecture patterns against the existing codebase (ARX-201).

### Options Evaluated

1. **Product Registry + Step Component Library** -- pure config, finite step types. Simple but rigid. Can't handle complex products like modular kitchens.
2. **Composable Aspect System** -- ECS-style composition. Maximum flexibility but high abstraction cost upfront.
3. **Hybrid Config + Custom Renderers (CHOSEN)** -- config-driven standard renderers for 80% of products, custom renderer escape hatch for the complex 20%.

## Findings

### Current State (as of April 2026)

~60% of the platform is already generic. Hat-specific code is well-localized in:

- **6 packages:** `hat-specifications`, `hat-core`, `hat-state`, `contract-schemas`, `prompt-engineering`, `shared-types`
- **HatStore** -- hardcoded phases (MATERIAL -> STRUCTURE -> EMBELLISHMENT -> COLOR -> EDIT -> ORDER)
- **Wizard components** -- one per hat step
- **Server actions** -- hat prompt assembly in `image.ts`
- **Assets** -- `/public/bases/`, `/masks/`, `/references/`, `/swatches/`

### Proposed Architecture

| Component | Purpose |
|-----------|---------|
| ProductType (DB) | name, slug, steps[], promptTemplates, assets, imageGenConfig |
| Standard Step Renderers (~7) | select-grid, color-picker, placement-editor, text-input, component-builder, freeform-edit, order |
| Custom Step Registry | Escape hatch for complex products |
| ProductStore | Generic MobX store replacing HatStore |
| Prompt Assembly Engine | Template interpolation + custom builder functions |

### Migration Path

Incremental: rename HatStore -> ProductStore, extract step configs from hardcoded components into DB, hat "falls out" as first configured product. Validate with hats first -- prove the generic system reproduces current hat behavior identically before adding new product types.

## Outcome

Shelved. The architecture is sound and the migration path is clear, but there's no immediate business need for a second product type. The 6-package hat-specific localization means this can be picked up later without architectural debt. The current hat wizard maps cleanly to standard renderers (select-grid, color-picker, freeform-edit).

## Open Questions

- What's the first non-hat product type? That determines which standard renderers are actually needed.
- Is DB-driven step config worth the complexity, or would code-level product configs (TypeScript registry) be simpler for the first 3-5 product types?
- The [[hat-atom-model]] coupling graph (leather changes form, straw changes finish) -- does this generalize to other products, or is it hat-specific?

## Sources

- Memory: `project_product_agnostic_spike.md`
- Linear: ARX-201
