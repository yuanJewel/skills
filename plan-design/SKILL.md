---
name: plan-design
description: When expanding an approved proposal into a detailed design, map files, interfaces, dependencies and recovery to acceptance. Independent review belongs to design-review.
metadata:
  version: "0.1.2"
---

# Detailed design

Pin the approved baseline and current implementation. Preserve settled scope. If a new contract is needed, identify the affected consumers and unresolved decision.

Map each behaviour to files, data flow, interface inputs, outputs and errors. Order changes by prerequisites and mixed-version compatibility. Use estimation when timing affects feasibility.

For partial completion describe detection, safe retry, rollback limits and forward recovery. Tie each criterion to a fixture, action, expected result and evidence location.

For requested independent assessment see [design-review](../design-review/SKILL.md).

## Guidance

- [task boundaries](references/task-boundaries.md)

## Examples and templates

- [plan](assets/plan.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#plan-design). Keep [LICENSE-SP.txt](LICENSE-SP.txt) with this package.
