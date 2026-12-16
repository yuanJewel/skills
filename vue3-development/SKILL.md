---
name: vue3-development
description: When implementing Vue 3 components or composables, trace reactive state and effect lifetime. Use vue-testing for behaviour tests.
metadata:
  version: "0.1.2"
---

# Vue 3 behaviour development

Locate the state owner. Derive values with computed properties and keep mutations explicit through events or store actions. Preserve prop and event contracts for existing consumers.

Scope watchers to the inputs that affect the result. Cancel stale work or ignore obsolete responses. Dispose subscriptions and timers on invalidation or unmount.

Limit changes to the affected interaction. Check loading, empty, error and retry states, including a rapid input change. Use playwright-e2e for browser-specific effects.

## Guidance

- [component contracts](references/component-contracts.md)
- [interaction states](references/interaction-states.md)
- [reactivity and effects](references/reactivity-and-effects.md)

## Examples and templates

- [component plan](assets/component-plan.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#vue3-development). Keep [LICENSE-VUE.txt](LICENSE-VUE.txt) with this package.
