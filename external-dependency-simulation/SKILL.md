---
name: external-dependency-simulation
description: When replacing an external service in local tests, model its contract and state transitions. Real integration needs separate evidence.
metadata:
  version: "0.1.2"
---

# External dependency simulation

Choose the boundary under test. A fake client can exercise domain decisions, while a local HTTP server also exposes serialisation and headers. Reject unexpected calls and disable outbound fallback.

Seed synthetic state per test. Match request shape, ordering, response codes and persistence. Simulate a committed write with a lost response and check retry deduplication.

Compare observations with the pinned contract. Document omitted provider behaviour and reset owned state and listeners per task-implementation.

## Guidance

- [contract and state](references/contract-and-state.md)
- [double selection](references/double-selection.md)
- [failure injection](references/failure-injection.md)

## Examples and templates

- [dependency matrix](assets/dependency-matrix.md)
- [http stub](assets/http-stub.json)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#external-dependency-simulation). Keep [LICENSE-EC.txt](LICENSE-EC.txt) with this package.
