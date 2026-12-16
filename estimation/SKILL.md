---
name: estimation
description: When estimating effort or elapsed time, account for dependencies, waiting and uncertain usage. Live context pressure belongs to context-budget.
metadata:
  version: "0.1.1"
---

# Time and resource estimation

Break work at observable outcomes. Use comparable work to bound active effort and identify assumptions behind the range. Mark missing usage unknown and retain prior measurements.

Order dependent steps and account for shared workers or equipment. Estimate elapsed time from the longest feasible chain including waits. Avoid counting parallel work twice or adding the same wait to every branch.

When assumptions change, reconcile measured work with the remaining range and explain which dependency changed the forecast.

## Guidance

- [calibration](references/calibration.md)
- [critical path and capacity](references/critical-path-and-capacity.md)

## Examples and templates

- [estimate](assets/estimate.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#estimation). Keep [LICENSE-EC.txt](LICENSE-EC.txt), [LICENSE-SP.txt](LICENSE-SP.txt) with this package.
