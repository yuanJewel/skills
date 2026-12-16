---
name: test-strategy
description: When planning or running tests for a change, choose observable behaviours, counterexamples and isolation by risk. Claim assessment belongs to verification-gate.
metadata:
  version: "0.1.3"
---

# Risk-driven test strategy

Trace the change to its user-visible effects and failure costs. Pick the smallest test that can actually observe each risk. Cross a real boundary when a substitute would hide the suspected fault.

Specify initial data, action, expected result and forbidden side effects. Include a counterexample that would catch an ineffective fix. Isolate mutable fixtures by worker and clean them up per task-implementation.

Record candidate, environment, actual results and remaining gaps. Use go-testing, pytest-patterns or vue-testing for framework details.

## Guidance

- [assertions and fixtures](references/assertions-and-fixtures.md)
- [parallel execution](references/parallel-execution.md)
- [risk and scope](references/risk-and-scope.md)

## Examples and templates

- [test plan](assets/test-plan.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#test-strategy). Keep [LICENSE-SP.txt](LICENSE-SP.txt) with this package.
