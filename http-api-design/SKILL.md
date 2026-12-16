---
name: http-api-design
description: When designing or changing HTTP endpoints, define access, request semantics, errors and retry behaviour. Use grpc-proto-contract for RPC schemas.
metadata:
  version: "0.1.2"
---

# HTTP API contract

Describe method, resource identity, required fields, omitted and null values, success body and stable error codes. Check caller identity and permission for the specific object before mutation.

For retryable writes bind the idempotency key to caller, operation and payload. Define concurrent duplicate handling, retention and conflict responses. Test loss of the first response.

Compare old clients against new fields, defaults and pagination order. Specify migration support for incompatible semantics.

## Guidance

- [http contract checklist](references/http-contract-checklist.md)
- [idempotency and pagination](references/idempotency-and-pagination.md)

## Examples and templates

- [endpoint contract](assets/endpoint-contract.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#http-api-design). Keep [LICENSE-EC.txt](LICENSE-EC.txt) with this package.
