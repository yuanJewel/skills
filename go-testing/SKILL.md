---
name: go-testing
description: When writing or diagnosing Go tests, choose table cases, HTTP fixtures and race checks. Production code design belongs to go-patterns.
metadata:
  version: "0.1.2"
---

# Go behaviour tests

Use named table cases for common behaviour with distinct inputs and expected errors. Isolate mutable values before parallel subtests. Check observable outputs and side effects.

Use httptest.ResponseRecorder for handler output and httptest.NewServer for client behaviour over local HTTP. Close bodies and register server cleanup per task-implementation.

Coordinate concurrent cases with explicit signals. Where supported, exercise shared paths with go test -race and report executed paths. A clean run covers only schedules exercised.

## Guidance

- [concurrency and fuzz](references/concurrency-and-fuzz.md)
- [integration isolation](references/integration-isolation.md)
- [unit and contract](references/unit-and-contract.md)

## Examples and templates

- [test evidence](assets/test-evidence.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#go-testing). Keep [LICENSE-EC.txt](LICENSE-EC.txt) with this package.
