---
name: design-review
description: When explicitly asked to independently review a detailed design, check implementation and recovery against the approved proposal. Use plan-review for outlines and change-review for code.
metadata:
  version: "0.1.0"
---

# Review a detailed design

Pin both revisions and the relevant existing contracts. Trace each changed behaviour through files, interfaces, data ownership and implementation dependencies. Identify any consumer missing from the migration.

Walk a failure between writes. Check error propagation, partial state, retry safety, compatibility during rollout and the last reversible point. If rollback loses data, examine forward recovery.

For each criterion name an executable setup, action and observable assertion, including a negative case. Distinguish proposed tests from results.

Report the location, conflicting evidence, consequence and smallest correction for each finding. Separate unknown inputs from defects and leave the design unchanged.

## Guidance

- [Review dimensions](references/review-dimensions.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#design-review). Keep [LICENSE-GS.txt](LICENSE-GS.txt) with this package.
