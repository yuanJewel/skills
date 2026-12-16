---
name: redis-patterns
description: When designing Redis keys, caches, leases or message handling, check expiry and duplicate effects. SQL migrations belong to mysql-migration-safety.
metadata:
  version: "0.1.2"
---

# Redis state and caching method

Define key namespace, type, owner and lifetime. Apply expiry atomically with creation where required. Distinguish absence, expiry and backend failure.

Trace stale cache fills racing with invalidation. Use versions or conditional updates where stale writes are unsafe. Check the effect of eviction and delayed retries.

Release leases only by atomic owner comparison. A paused worker may outlive its lease, so protect downstream writes with fencing where needed. Deduplicate redelivery and acknowledge after durable processing.

For local checks use isolated synthetic inputs. Remove only fixtures created for this run per task-implementation.

## Guidance

- [cache consistency](references/cache-consistency.md)
- [clients and cluster](references/clients-and-cluster.md)
- [data model and ttl](references/data-model-and-ttl.md)
- [locking and idempotency](references/locking-and-idempotency.md)

## Examples and templates

- [go cache aside](assets/go-cache-aside.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#redis-patterns). Keep [LICENSE-RD.txt](LICENSE-RD.txt) with this package.
