---
type: decision
title: "Edit Step — Chat Interface with Version History"
date: 2026-04-01
status: active
tags: [wizard, ux, image-pipeline, edit]
superseded_by: ""
---

# Edit Step — Chat Interface with Version History

## Context

The Edit step allows freeform natural-language modifications to the generated hat image via OpenAI image editing. Users type instructions ("make the brim wider", "add vintage distressing") and the AI applies them iteratively. Without version tracking, users had no visibility into what the hat looked like at each edit and no way to revert to a previous version.

## Decision

Built a chat-based edit interface with inline image thumbnails, non-destructive preview, and destructive restore. ARX-192, merged to dev (commit 517187d, PR #185).

### EditStore Architecture

`EditState` renamed to `EditStore` at `lib/state/EditStore.ts`. Kept in `lib/state/` per existing sub-store pattern — pushed back on the ticket's suggestion to move to `stores/`.

- `EditChatEntry`: `{ role, text, timestamp, imageUrl: string | null, versionIndex?: number }`
- Constructor takes `onRestoreVersion: (image: BaseImage) => void` callback (same pattern as GenerationTracker)
- HatStore wires: `(image) => this.images.setStageImage("edited", image)`

### Version Data Flow

1. **First user message:** `editHat()` calls `addEditVersion(sourceImage)` to register starting image as version 0, then `addEditMessage("user", instruction, sourceImage)` with versionIndex=0
2. **Assistant response:** `addEditVersion(result.image)` first, then `addEditMessage("assistant", text || "Edit applied", result.image)` — always adds a message even without assistantText
3. **Thumbnail click:** `previewEditVersion(versionIndex)` — non-destructive, shows in preview panel via the ImagePipelineState -> PreviewPanel chain
4. **"Use this version":** `restoreEditVersion(versionIndex)` — destructive, truncates forward versions AND chat history
5. **Version indicator:** inline bar below chat: "Viewing version X of Y" + "Use this version" button when `total > 1 && current < total`

No lightbox/dialog — thumbnails click directly updates the existing preview panel, reusing the ImagePipelineState -> PreviewPanel chain.

### Draft Persistence

- `editVersions` (BaseImage[]) and `editVersionIndex` added to DraftSnapshot (version bumped to 2)
- Chat entries persist `versionIndex` but NOT `imageUrl` — stripped on save to avoid localStorage bloat
- `restoreFromDraft(versions, versionIndex)` reconstructs `imageUrl` from the version array on load
- `initVersions` guard: only called if `editVersionInfo.total === 0` to avoid clobbering restored versions

## Alternatives Considered

- **Lightbox dialog for version preview**: Initially implemented, then removed. Dialog `onOpenChange` handler was restoring to latest version, undoing the user's selection. Reusing the preview panel is simpler and consistent with the rest of the app.
- **Separate version gallery**: Would pull the user out of the chat flow. The inline thumbnails keep the conversation context.
- **No version history, just undo/redo**: Insufficient for iterative editing where users might want to jump back 3 versions. Sequential undo is slower.

## Consequences

- The Edit step depends on the [[wizard-navigation|forward-only constraint]] — it assumes the base hat image won't change underneath it.
- Draft persistence adds ~2KB per saved version (base64 stripped, only URLs kept). DraftSnapshot is at version 2.
- The `restoreEditVersion` truncation is intentional but destructive — there's no "redo" after restoring an earlier version.
- ORDER -> EDIT back-nav is preserved in the [[wizard-navigation]], allowing users to return and make additional edits before placing an order.

### Bugs Found During Implementation

- `initVersions(null)` set `editVersionIndex = -1`, causing first message to get `versionIndex: -1` and breaking persistence. Fix: `editHat()` calls `addEditVersion(sourceImage)` before first message.
- Missing assistant message when `assistantText` was falsy: image thumbnail was silently swallowed. Fix: fall back to "Edit applied" text.

As of April 2026: 77 tests (46 EditStore + 31 EditStep), 1522 total passing.

## Key Files

- `src/lib/state/EditStore.ts` — version tracking, preview/restore, draft serialization
- `src/stores/HatStore.ts` — EditStore wiring, draft save/load
- `src/lib/drafts.ts` — DraftSnapshot v2 with edit versions
- `src/components/wizard/EditStep.tsx` — chat UI, thumbnails, version indicator bar

## Sources

- ARX-192: Edit chat image history (PR #185)
- PR #185 simplify pass (-260 lines, dead code removed)
