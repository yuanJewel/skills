---
name: context-budget
description: When a live session is running short of context, assess available space and choose how to continue. Use estimation for cumulative cost.
metadata:
  version: "0.1.1"
---

# Context budget

Use a recent reading of the effective window and current occupancy for the same session and units. Account for reserved output according to host semantics. Cumulative usage cannot establish occupancy.

If either value is missing or stale, report unknown. Distinguish request size errors from evidence that the window is full.

Compare the remaining space with the next input and expected output. Read selected sections, narrow verbose results or refer to durable evidence. Use host compaction when available and appropriate.

If pausing, use [context-handoff](../context-handoff/SKILL.md) to preserve unresolved decisions and work in flight. Follow configured host limits.

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#context-budget). Original work under the [library license](../LICENSE).
