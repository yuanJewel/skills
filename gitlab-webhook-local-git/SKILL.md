---
name: gitlab-webhook-local-git
description: When implementing GitLab webhook handling, check event identity, redelivery and ordering with isolated fixtures. Live registration is outside this method.
metadata:
  version: "0.1.2"
---

# GitLab events and the local Git boundary

Validate the configured sender proof before processing. Check project, event type, ref and action against the subscription. Reject mismatched or incomplete events without side effects.

Distinguish delivery attempts from logical events. Persist deduplication alongside the effect and reconcile stale updates against current revision state. Account for branch deletion and recreation.

Replay duplicates and reversed deliveries. If object ancestry matters, use disposable local repositories with synthetic commits, disabled hooks and no network remotes. Clean them up per task-implementation.

## Guidance

- [auth and events](references/auth-and-events.md)
- [delivery and idempotency](references/delivery-and-idempotency.md)
- [local git boundary](references/local-git-boundary.md)

## Examples and templates

- [synthetic events](assets/synthetic-events.json)
- [webhook coverage](assets/webhook-coverage.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#gitlab-webhook-local-git). Keep [LICENSE-EC.txt](LICENSE-EC.txt) with this package.
