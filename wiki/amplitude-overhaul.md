---
type: decision
title: "Amplitude Analytics Overhaul"
date: 2026-04-02
status: active
tags: [amplitude, testing, claude-code, agent-teams]
superseded_by: ""
---

# Amplitude Analytics Overhaul

## Context

ArxFlow had 41 Amplitude events accumulated organically. Many were near-duplicates (separate events for material_selected, structure_selected, embellishment_selected instead of one design_choice event with a `choice_type` property). The dashboard was sprawling and hard to read. No one could answer basic product questions ("how far do users get?", "is AI generation reliable?") without manual event counting.

## Decision

Consolidated 41 events into 11, built an 8-chart product health dashboard, and used MobX reactions for events that must never be missed or double-fired.

### The 11 Events

| Event | Replaces | Key Design |
|-------|----------|------------|
| `trackWizardStep` | viewed/completed/revisited | `action` prop discriminates |
| `trackDesignChoice` | material/structure/embellishment/colorMode/rope/logo | `choice_type` discriminates |
| `trackGenerationStarted` | kept | Funnel-gated |
| `trackGenerationCompleted` | kept | Funnel-gated |
| `trackGenerationFailed` | kept | Absorbs error_displayed |
| `trackGenerationCancelled` | kept | Not gated |
| `trackEditSubmitted` | renamed | From edit_instruction_submitted |
| `trackOrderSubmitted` | kept | |
| `trackOrderCompleted` | succeeded + failed | `outcome` prop discriminates |
| `trackFeedbackSubmitted` | generation + order feedback | `feedback_type` discriminates |
| `trackSessionStarted` | flow_started + embed_context_detected | `origin_channel` on envelope eliminates channel-specific events |

### Architecture Decisions

- **MobX reactions** handle `wizard_step` and `order_completed` -- auto-fires, impossible to miss/double-fire
- **Envelope/gating infra** preserved: `buildEnvelope`, `setAnalyticsContext`, `clearAnalyticsContext`, `shouldEmitFunnelEvent`
- `origin_channel` on envelope eliminates channel-specific events
- Dashboard built via Amplitude MCP: `query_dataset` -> `save_chart_edits` -> `create_dashboard`

### Execution

3-agent sequential pipeline: core-rewriter -> migrator -> validator. This became the reference implementation for the [[agent-team-patterns|sequential pipeline pattern]].

## Alternatives Considered

- **Just add a dashboard over existing events** -- rejected because 41 events with inconsistent naming made queries fragile. The dashboard would have been built on sand.
- **Segment/PostHog migration** -- rejected because the problem was event design, not the analytics platform.

## Consequences

- 8-chart dashboard answers the 8 core product questions directly.
- As of April 2026, embed channel dramatically outperforms standalone in conversions despite fewer sessions.
- Generation success rate swings 60-70% average, `api_error` is dominant failure cause.
- Embellishments step is the biggest time sink (~168s avg) -- triggers AI generation.
- Pending: Chart 7 still uses old `generation_feedback_submitted` event; needs swap to `feedback_submitted` once new event receives data.

## Sources

- Memory: `project_amplitude_overhaul.md`
- Dashboard: https://app.amplitude.com/analytics/arxflow-955877/dashboard/5em3t5ch
- Spec: `specs/amplitude-overhaul-result.md`
- Spec: `specs/amplitude-implementation-agent-team.md`
