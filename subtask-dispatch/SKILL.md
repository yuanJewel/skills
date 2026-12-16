---
name: subtask-dispatch
description: When delegating an authorised independent task, assign disjoint writes and reconcile execution and results. Keep tightly coupled edits together.
metadata:
  version: "0.1.2"
---

# Subtask dispatch and acceptance

Define an independently checkable result, input version, exclusions, owner, write set and return location. Compare dependencies and capacity with actual host limits before starting work.

Associate the task with the returned handle. If dispatch is uncertain, check the original execution and retain its allocation. Use [session-takeover](../session-takeover/SKILL.md) before reassignment.

Match every assigned item to its receipt, candidate, evidence and omissions. Follow section links to actual results. Reconcile terminal states, child work and released resources separately from delivery.

## Guidance

- [adapters](references/adapters.md)
- [resource accounting](references/resource-accounting.md)

## Examples and templates

- [task brief](assets/task-brief.md)
- [task receipt](assets/task-receipt.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#subtask-dispatch). Keep [LICENSE-SP.txt](LICENSE-SP.txt) with this package.
