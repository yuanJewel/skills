---
name: verification-gate
description: When asked to assess a completion or acceptance claim, determine what the evidence supports. Use test-strategy for test design and change-review for implementation review.
metadata:
  version: "0.1.3"
---

# Claim and evidence verification

State the claim as an observable criterion for an exact candidate and environment. Match the input revision, executed command or review, terminal outcome and actual assertions to that criterion.

A queued job proves submission only. If the candidate changed, identify affected evidence and the smallest check that could resolve uncertainty. Preserve conflicting observations.

## Statuses and wording

Use PASSED for a demonstrated match and FAILED for an observed contradiction. BLOCKED describes missing prerequisites or inconclusive execution. Use N/A only with an applicability reason.

Distinguish work never run from a failed check. Name the tested scope and outstanding uncertainty. Project owners decide what those results mean for release.

## Guidance

- [evidence semantics](references/evidence-semantics.md)

## Examples and templates

- [verification summary](assets/verification-summary.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#verification-gate). Keep [LICENSE-SP.txt](LICENSE-SP.txt) with this package.
