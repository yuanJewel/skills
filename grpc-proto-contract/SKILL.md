---
name: grpc-proto-contract
description: When evolving Protobuf or gRPC interfaces, check wire compatibility, generated APIs and mixed versions. Use http-api-design for HTTP endpoints.
metadata:
  version: "0.1.2"
---

# Protobuf and gRPC contracts

Compare field numbers, wire types, presence and enum defaults against deployed descriptors. Reserve removed names and numbers. Check generated names and JSON consumers even for wire-compatible changes.

Use the project's generator and plugin versions in an authorised output location. Inspect generated diffs for drift. If generation is unavailable, identify unverified bindings.

Exercise old and new peers in both directions, including unknown values, deadlines and cancellation. Before rollback check that old readers can process persisted new messages.

For local checks use isolated synthetic inputs. Remove only fixtures created for this run per task-implementation.

## Guidance

- [grpc runtime contract](references/grpc-runtime-contract.md)
- [schema evolution](references/schema-evolution.md)

## Examples and templates

- [contract review](assets/contract-review.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#grpc-proto-contract). Keep [LICENSE-GH.txt](LICENSE-GH.txt), [LICENSE-PB.txt](LICENSE-PB.txt), [NOTICE.md](NOTICE.md) with this package.
