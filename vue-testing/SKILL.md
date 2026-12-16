---
name: vue-testing
description: When testing Vue components, Pinia stores or composables, assert reactive behaviour. Use playwright-e2e for browser-specific evidence.
metadata:
  version: "0.1.2"
---

# Vue behaviour testing

Drive public props and user events. Assert rendered content, emitted values and error recovery. Use a fresh Pinia per test and choose real actions when their effects are under test.

Await Vue updates for reactive writes and settle controlled promises for async work. Resolve requests out of order to expose stale responses. Unmount and check listener disposal per task-implementation.

Use a real browser for focus, layout or navigation claims. Record which child components and stores were stubbed.

## Guidance

- [component and async](references/component-and-async.md)
- [pinia and composables](references/pinia-and-composables.md)

## Examples and templates

- [vue test plan](assets/vue-test-plan.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#vue-testing). Keep [LICENSE-GH.txt](LICENSE-GH.txt), [LICENSE-VUE.txt](LICENSE-VUE.txt) with this package.
