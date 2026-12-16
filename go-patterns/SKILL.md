---
name: go-patterns
description: When changing Go code, choose package boundaries, interfaces and concurrency ownership. Use go-testing for test cases.
metadata:
  version: "0.1.2"
---

# Go implementation trade-offs

Follow dependency direction and keep invariants inside the owning package. Introduce a small consumer interface where implementations vary. Preserve meaningful error identity across wrapping.

Assign mutable state to one goroutine or protect the complete invariant under a lock. Define who closes each channel and how a blocked send or receive observes cancellation.

Trace early returns for leaked bodies, timers and workers. Wait for owned goroutines to exit. Check cancellation and partial initialisation with go-testing.

## Guidance

- [concurrency](references/concurrency.md)
- [design and lifecycle](references/design-and-lifecycle.md)

## Examples and templates

- [go change checklist](assets/go-change-checklist.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#go-patterns). Keep [LICENSE-EC.txt](LICENSE-EC.txt) with this package.
