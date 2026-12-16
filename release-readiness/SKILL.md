---
name: release-readiness
description: When assessing a release candidate, relate applicable evidence and residual risk to the project's release conditions. Deployment mechanics belong to deployment-patterns.
metadata:
  version: "0.1.3"
---

# Pre-release readiness check

Identify the exact build, configuration, migrations and target. Map project requirements to applicable checks, reviews and any required decisions. Record where environments or versions differ.

For each change since verification, trace affected behaviours and reuse evidence for unchanged paths. Use test-strategy to target uncovered risk.

Describe user impact, exposure, detection and available recovery. Distinguish observed failures from unknowns and state which decision remains with whom. A recommendation does not initiate deployment.

## Guidance

- [acceptance and external boundaries](references/acceptance-and-external-boundaries.md)
- [candidate and evidence](references/candidate-and-evidence.md)

## Examples and templates

- [release readiness](assets/release-readiness.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#release-readiness). Keep [LICENSE-EC.txt](LICENSE-EC.txt), [LICENSE-SP.txt](LICENSE-SP.txt) with this package.
