---
name: playwright-e2e
description: When verifying a user journey in Playwright, exercise browser behaviour with reliable waits. Use vue-testing for isolated component tests.
metadata:
  version: "0.1.2"
---

# Playwright end-to-end verification

Choose a user outcome that requires a browser. Isolate browser contexts and server-side data by worker. Document intercepted endpoints and which interactions still reach a real service.

Locate controls by accessible role and name. Register event waits before the triggering action. Assert visible outcomes with retrying assertions and check persistence after navigation when relevant.

On failure retain sanitised trace excerpts and the failed assertion. Distinguish a locator mismatch from an application fault. Close contexts and remove owned data per task-implementation.

## Guidance

- [isolation and sharding](references/isolation-and-sharding.md)
- [locators and waits](references/locators-and-waits.md)
- [mock boundaries](references/mock-boundaries.md)

## Examples and templates

- [e2e evidence](assets/e2e-evidence.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#playwright-e2e). Keep [LICENSE-AN.txt](LICENSE-AN.txt), [LICENSE-WS.txt](LICENSE-WS.txt), [NOTICE.md](NOTICE.md) with this package.
