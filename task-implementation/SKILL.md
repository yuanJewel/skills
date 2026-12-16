---
name: task-implementation
description: When assigned to implement an authorised change, edit the owned scope and verify behaviour. Use session-takeover for transferred work and change-review for independent review.
metadata:
  version: "0.1.2"
---

# Implementing per approved task

Confirm the baseline, intended behaviour, constraints and sole writer for affected files. A direct change request may supply these inputs. For inherited work verify [session-takeover](../session-takeover/SKILL.md).

Trace the affected path and change the smallest coherent unit, including dependent callers. Preserve unrelated edits. If the contract changes, isolate the affected decision.

Exercise the changed path and a relevant failure. Compare expected and actual observations, inspect the final diff and report the candidate, evidence and gaps.

Clean up resources created for this work only after checking ownership, active users and retention needs.

## Guidance

- [cleanup](references/cleanup.md)
- [deviation](references/deviation.md)

## Examples and templates

- [implementation receipt](assets/implementation-receipt.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#task-implementation). Keep [LICENSE-SP.txt](LICENSE-SP.txt) with this package.
