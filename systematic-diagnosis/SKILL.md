---
name: systematic-diagnosis
description: When investigating a fault or regression, test competing explanations against observations. Use guided-evidence-collection for inaccessible environments.
metadata:
  version: "0.1.4"
---

# Systematic diagnosis

Define expected and observed behaviour for the same input, revision and environment. Compare a failing example with a known good one. Locate the earliest divergence across component boundaries.

For each plausible cause predict a different observable result. Choose a low-impact probe that distinguishes them. Correlate timestamps and request identities before interpreting downstream symptoms.

Keep an intermittent observation separate from a confirmed cause. For an authorised fix use task-implementation and repeat the reproducer and control case.

## Guidance

- [boundaries and performance](references/boundaries-and-performance.md)
- [evidence and hypotheses](references/evidence-and-hypotheses.md)
- [local diagnostic map](references/local-diagnostic-map.md)
- [probe safety](references/probe-safety.md)
- [reproduction and hypotheses](references/reproduction-and-hypotheses.md)

## Examples and templates

- [diagnosis report](assets/diagnosis-report.md)
- [hypothesis ledger](assets/hypothesis-ledger.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#systematic-diagnosis). Keep [LICENSE-AD.txt](LICENSE-AD.txt), [LICENSE-HM.txt](LICENSE-HM.txt), [LICENSE-SP.txt](LICENSE-SP.txt), [LICENSE-WS.txt](LICENSE-WS.txt) with this package.
