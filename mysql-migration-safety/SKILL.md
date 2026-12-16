---
name: mysql-migration-safety
description: When preparing a MySQL schema change or backfill, evaluate locking, application compatibility and recovery. Ordinary reads need no migration plan.
metadata:
  version: "0.1.2"
---

# MySQL migration safety

Confirm actual server version, storage engine, table size and active transactions. Check supported DDL algorithms and metadata lock behaviour for the exact operation. Test uncertain behaviour on an isolated matching engine.

Introduce compatible structures before dependent writers. Backfill in bounded key ranges with durable progress and idempotent predicates. Reconcile concurrent changes and verify invariants before removing old fields.

After interruption inspect the actual schema and last committed range. Account for implicit commits and data loss before reversing DDL. Prefer forward repair when new writes cannot be reconstructed.

For local checks use isolated synthetic inputs. Remove only fixtures created for this run per task-implementation.

## Guidance

- [ddl and locks](references/ddl-and-locks.md)
- [migration phases](references/migration-phases.md)

## Examples and templates

- [migration plan](assets/migration-plan.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#mysql-migration-safety). Keep [LICENSE-EC.txt](LICENSE-EC.txt) with this package.
