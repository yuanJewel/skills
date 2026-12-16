---
name: change-review
description: When independently reviewing an implementation candidate, check the changed content and affected callers. Use plan-review for proposals and design-review for detailed designs.
metadata:
  version: "0.1.4"
---

# Candidate change review

Pin base and candidate, including added, deleted, generated and relevant untracked files. Identify the source of generated changes. State exclusions and check for drift before reporting.

Trace the actual diff from inputs to observable effects. Compare success and error paths with the requirement and existing callers. Look for a concrete input that exposes a regression.

Give location, reproduction or reasoning, expected and actual effects, and affected users. Separate preferences from defects. If evidence changes, revisit affected findings.

## Guidance

- [review contract](references/review-contract.md)

## Examples and templates

- [review](assets/review.md)

## Tools

- [candidate manifest](scripts/candidate-manifest.py)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#change-review). Keep [LICENSE-MT.txt](LICENSE-MT.txt), [LICENSE-VL.txt](LICENSE-VL.txt) with this package.
