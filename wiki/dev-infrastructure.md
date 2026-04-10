---
type: integration
title: "Development Infrastructure"
tags: [tooling, claude-code, ci, deployment, neon, prisma]
status: production
last_verified: 2026-04-10
---

# Development Infrastructure

## Overview

ArxFlow's development infrastructure centers on git worktrees for parallel work, Neon database branching for safe experimentation, Beads for agent task coordination, and automated tooling hooks.

## Architecture

### Git Worktrees

Worktrees enable parallel feature branches without stashing or switching. Setup is fully automated:

1. **Git `post-checkout` hook** (`.git/hooks/post-checkout`) -- fires on `git worktree add`, detects worktree via `git-dir != git-common-dir`, runs `setup-worktree.sh`
2. **Claude Code `PostToolUse` hook** (`.claude/settings.json`, matcher `EnterWorktree`) -- fires when Claude Code creates a worktree

`setup-worktree.sh` symlinks `.env.local` files from the main repo and installs deps. Without it, builds crash with missing `DATABASE_URL`.

**Caveat:** The git hook is local-only (`.git/hooks/` is not version-controlled). After recloning, it must be recreated. The Claude Code hook in `settings.json` is version-controlled and always works.

**Subagent worktree gotcha:** Subagents don't reliably inherit the working directory when targeting a worktree. Some agents committed to the main repo instead of the worktree. Fix: include `cd /path/to/worktree &&` at the start of the first bash command in every subagent prompt, or add an explicit first step to verify the branch.

### Neon Database Branching

As of April 2026, Neon project `arxflow-db` (`bitter-lab-35159279`) has isolated environments:

| Environment | Neon Branch | Purpose |
|-------------|-------------|---------|
| Production (Vercel) | `main` | Live customer data |
| Preview deploys | Auto-branched by Vercel-Neon integration | Per-deploy isolation |
| Local dev | `dev` (`br-dark-snow-aht4bcpj`) | Copy-on-write fork of prod -- safe to experiment |
| CI tests | Local Postgres container | `127.0.0.1:5432/arxflow_test` |
| CI migrations | `main` via GitHub secret | Schema changes deployed on push to `main` |

Previously local dev hit prod directly. The dev branch is a copy-on-write fork -- same data, safe to experiment. Resync with: `neon branches reset dev --parent --project-id bitter-lab-35159279`.

`.env.local` in both apps points to the dev branch (gitignored, symlinked by worktree setup). No code changes needed -- `packages/database/src/client.ts` reads `DATABASE_URL` from env.

### Beads Task Tracker

Beads (`bd`) is the agent-facing work queue -- structured tasks with dependencies for coordinating multi-step agent work across sessions. Installed as of March 2026 (v0.60.0).

- **Stealth mode:** `.beads/` hidden via `.git/info/exclude` (not `.gitignore`)
- **Backend:** Dolt server auto-starts on `bd` commands; data in `.beads/dolt/`
- **Hooks:** SessionStart + PreCompact fire `bd prime --stealth`
- **Convention:** Linear stays canonical for human project management; Beads is agent-only. When a beads task maps to a Linear ticket, include the ARX- ID in the title.

Key commands: `bd ready` (unblocked tasks), `bd create`, `bd update --status in-progress`, `bd close "<summary>"`.

### Asset Loading (Post-Migration)

As of April 2026 (ARX-198), the `resolveAssetUrl()` indirection was removed from 18 call sites across 10 files. It was a no-op passthrough (manifest was `{}`). Static wizard images migrated to `next/image` `<Image>` for WebP optimization, responsive sizing, and lazy loading.

What was kept:
- `resolveBlobUrl` in `lib/blob-manifest.ts` -- still used by server-side AI pipeline
- `lib/services/storage.ts` -- dynamic Blob uploads
- Data URI images stay as native `<img>` (can't use `next/image`)

What was deleted:
- `resolveAssetUrl()` utility
- `upload-assets-to-blob.ts` script and `upload:assets` build step

### Linear Ticket Format

All Linear issues follow a structured template: Goal, Current state, Scope, Done when, Do not change. All 5 sections required -- write "TBD" rather than omitting. Title prefix matches the label (`fix`=Bug, `feature`=Feature, `refactor`=Improvement).

## Constraints

- Git `post-checkout` hooks are local-only and lost on reclone
- Neon dev branch can drift from prod schema if migrations aren't run locally
- Beads Dolt server must be running for `bd` commands (auto-starts, but can fail silently)

## History

- **March 2026:** Beads installed, Neon dev branch created
- **April 2026:** Worktree setup automated via hooks, asset loading migration completed, Linear ticket format standardized, [[ci-quality-patterns|weekly audit]] wired 7 hooks

## Sources

- Memory: `feedback_worktree_setup.md`
- Memory: `feedback_subagent_worktree_cd.md`
- Memory: `project_beads_integration.md`
- Memory: `project_neon_dev_branch.md`
- Memory: `feedback_linear_ticket_format.md`
- Memory: `project_arx198_asset_loading.md`
