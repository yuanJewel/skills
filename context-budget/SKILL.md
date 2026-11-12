---
name: context-budget
description: During an active AI session, measure context pressure, apply configurable proportional warning and handover limits, and close phases before context is lost. Checkpoint contents and recovery belong to context-handoff; cumulative cost estimates belong to estimation. Short Q&A needs no persistent budget file.
metadata:
  version: "0.1.0"
---

# Context budget

Decide when to warn, save and continue with less context.
Use [context-handoff](../context-handoff/SKILL.md) for what to save, where to keep it and how to resume; reuse the project's existing state entry.

## Measure

- Take the current model/session, effective window, latest occupancy reading and its sampling time/meaning, project thresholds, host compaction limits and in-flight state.
- Window `W`: use the host's current display or applicable project configuration, accounting for host reservations.
  If unavailable, use the smallest evidenced window among applicable candidates and label it an estimate with its basis; no known minimum means unknown.
  Recalculate when the model, host or window configuration changes.
- Occupancy `C`: use current context usage, not cumulative billing, subscription allowance, cache hit rate or child-agent usage.
  Missing, stale or post-compaction empty readings mean unknown, never zero; do not invent a percentage from message counts or intuition.
  When either input is unknown, close phases and checkpoint before large operations without claiming a threshold was crossed.
- With compatible readings, pressure is `C / W`; label measured versus estimated values and keep their basis and sample time in existing state.
- Use project warning `R` and working limit `L`; otherwise default to `R = 0.60`, `L = 0.80`, with `0 < R < L < 1`.
  These are configurable working lines, not official model limits.
  If the host auto-compacts at `A`, keep `L` strictly below `A`, lowering `R` as needed.
  Reserve room for the checkpoint, output/reasoning and pending tool results; reaching the hard window is too late.
  Invalid thresholds or insufficient margin -> checkpoint now and report the gap; do not continue on an invalid budget.
  Unknown `A` -> record the uncertainty and checkpoint early; do not promise to precede host compaction.
- Each parent and child session has its own window, readings and warning cycle; never pool them into one occupancy ratio.

## Act at a useful boundary

1. **Warning:** on first reaching `R`, report pressure, uncertainty, current phase and checkpoint location through the existing communication surface.
   Warn once per cycle, but always report escalation to `L`; reset the cycle after a verified successful transition or a confirmed model/window change.
   In unattended work, write the notice in authorised task state or the receipt and continue the applicable branch without waiting for a reply.
   A warning creates no approval step.
2. **Working limit:** at `L`, or before an operation expected to cross it, open no new complex branch; reach a safe point and follow "Preserve before transition".
   Before loading a large file or tool result, bound the read to relevant sections or a summary when the whole input could cross the limit.
   If its size is unknown, choose bounded reads rather than treating it as safe.
3. **Phase complete:** deliver verified results and refresh any needed continuation checkpoint even below `R`.
   A completed task ends normally; otherwise continue authorised work when capacity permits.
   Phase closure alone does not require compaction or a new session, and short Q&A creates no state file.

## Preserve before transition

1. Check in-flight execution first.
   A subtask or tool running or in an unknown state -> do not compact or change session.
   Follow [context-handoff takeover rules](../context-handoff/references/takeover.md) to verify, wait or use already authorised controls; pressure grants no permission to stop work.
2. Save through [context-handoff](../context-handoff/SKILL.md) to the project's authorised, successor-readable location.
   Read back and verify that the checkpoint was saved before compaction or opening a replacement session.
   No writable location, failed write or incomplete read-back -> retain current history and saved material, report the unsaved gap, and do not transition.
   A copyable continuation note may expose the gap; it is not proof of persistence.
3. Use only an already authorised, supported host compaction or new-session mechanism.
   Without that capability, report the checkpoint entry and the remaining continuation action; never claim it ran.
   A saved checkpoint does not itself grant session-creation permission.
4. After one compaction, verify success and obtain a fresh reading; never infer success or zero occupancy from a request acknowledgement.
   If pressure is still at or above `R`, use a new session through the same persistence and in-flight checks; do not compact repeatedly.
   An absent fresh reading remains unknown: retain the continuation entry and use phase-based closure, without retrying compaction in a loop.
   Failed compaction -> preserve the prior checkpoint and available history, report the actual state and use the supported continuation route.
5. Resume through context-handoff, checking current facts and authorisation before work.
   Reset the cycle after a verified successful transition or a confirmed model/window change; retain cumulative cost records separately.

## Boundaries and completion

Use only permitted, visible telemetry; do not read credential files or their contents to obtain measurements.
Checkpoints must contain no secrets, passwords, authentication tokens or contents from credential paths; record safe evidence locators only.
Do not install hooks, change host configuration, poll in the background or assume this text controls host auto-compaction.
Do not create a second state store or expand authority to send messages, stop tools or launch sessions.

Completion means the notice or phase result and any required checkpoint are verifiable, with unknown readings, unsaved gaps and the next action explicit.
No transition is complete while its execution state is unknown.
Routine measurement suits `low/low`; uncertain capacity or transition failures suit `normal/high`, resolved through the project's resource mapping.

## Sources

1. No directly adopted external source; this package defines an own-authored proportional scheduling policy.
2. Wording and decision flow are own-authored, pending host behaviour verification; general context-budgeting ideas inform the policy.
   No scripts, hooks, absolute window sizes or host-specific guarantees are included. Checkpoint and recovery contracts remain in context-handoff.
3. No third-party license file is required; the root [LICENSE](../LICENSE) applies.
