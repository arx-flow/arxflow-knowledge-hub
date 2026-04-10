---
type: decision
title: "Wizard Navigation — Forward-Only with Create/Refine Chunks"
date: 2026-03-27
status: active
tags: [wizard, ux, navigation]
superseded_by: ""
---

# Wizard Navigation — Forward-Only with Create/Refine Chunks

## Context

The hat designer wizard flows through six phases: **Material -> Structure -> Embellishments -> Color -> Edit -> ORDER**. Early versions allowed free navigation in any direction. This caused a critical pipeline problem: going backward and regenerating destroyed downstream AI context. Changing embroidery then regenerating color lost the logo because `clearDownstreamImages()` wiped intermediate state.

Users also saw confusing dual CTAs on their first visit to Embellishments — a standalone Generate button alongside the nav Continue button (ARX-193).

## Decision

The wizard is split into two navigation chunks with a generation gate between them.

**Create chunk** (Material, Structure, Embellishments): Free navigation in any direction. Back buttons and tab clicks work. These steps configure the design spec without AI generation.

**Refine chunk** (Color, Edit): Forward-only. Back buttons hidden (`hideBackButton={true}`). Tabs for earlier steps are disabled with completed checkmarks. The only escape is "Start New" (see below).

**Generation gate**: Embellishments -> Color transition requires AI generation. The Continue button shows "Generate first" when disabled. The Color tab enforces the same gate. This is the single point where the AI pipeline kicks in.

**Single-path first visit** (ARX-193): On first visit to Embellishments, the nav shows `[Structure] [Generate]` only — no standalone GenerateActions. Return visits show a standalone "Regenerate" above `[Structure] [Continue]`. Implementation: `isCurrentPhaseGenerated` swaps the `onContinue` handler between generate and nextStep, zero store changes required.

**Start New** replaces destructive Reset: `HatStore.startNew()` auto-saves the current image to the gallery, shows a toast, then resets to blank slate. No confirmation dialog. `store.reset()` still exists for sign-out, post-order, and internal resets where auto-save is inappropriate. The "Start over" hint only appears from Color onward.

**ORDER -> EDIT back-nav** is preserved (safe, no cascade risk).

## Alternatives Considered

- **Full free navigation with smart re-generation**: Would require tracking which downstream images are still valid relative to the current spec. Complex state management for marginal UX benefit — users rarely need to go backward after generating.
- **Confirmation dialogs on backward nav**: Adds friction without solving the pipeline problem. Users click through dialogs reflexively.
- **Separate Generate page**: Would break the wizard mental model. Generation is a gate, not a destination.

## Consequences

- Users cannot iterate on Material/Structure after Color generation without starting a new design. This is intentional — the [[design-system]] enforces a progressive disclosure philosophy.
- `maxReachedStepIndex` in HatStore prevents skipping ahead but allows re-visiting completed Create steps.
- `WizardNavState` methods (`prevStep`, `goToStep`, `canGoBack`) are retained for `goBackToEdit()` and `restoreFromResume()`.
- Cascading clear logic in `updateDesignSpec` remains as defense-in-depth.
- Draft persistence (DraftSnapshot v2) supports mid-wizard resume with version restoration.
- The [[color-step-redesign]] and [[edit-chat-interface]] designs both rely on the forward-only constraint — they assume their inputs are stable.

## Key Files

- `src/components/wizard/GenerateButton.tsx` — generation gate + single-path logic
- `src/components/wizard/StepTabs.tsx` — tab disable logic for Refine chunk
- `src/components/wizard/EditStep.tsx` — ORDER->EDIT back-nav
- `src/stores/HatStore.ts` — `startNew()`, `WizardNavState`, phase management

## Sources

- ARX-160: Forward-only wizard (PR #181)
- ARX-193: Single-path wizard merge (commit e962089)
- User feedback on Reset button behavior (2026-03-28)
