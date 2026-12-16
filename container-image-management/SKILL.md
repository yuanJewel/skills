---
name: container-image-management
description: When building, distributing or retiring container images, verify digests and platform coverage. Use deployment-patterns for traffic changes.
metadata:
  version: "0.1.3"
---

# Container image management

Pin the build context, base digests and target platforms. Keep sensitive data out of context and layers. Record the resulting index and platform manifest digests separately.

After copying, read the destination by digest. Compare OS, architecture, variant and child manifests. If media types changed, verify layer and configuration equivalence before reporting a match.

Preserve known working and rollback references on partial publication. Check dependent tags and running users before scoped removal. Clean local build resources per task-implementation.

## Guidance

- [build and copy](references/build-and-copy.md)
- [harbor verification](references/harbor-verification.md)
- [pipeline and policy](references/pipeline-and-policy.md)
- [recovery and retention](references/recovery-and-retention.md)
- [source and platforms](references/source-and-platforms.md)
- [technical sources](references/technical-sources.md)

## Examples and templates

- [image operation](assets/image-operation.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#container-image-management). Keep [LICENSE-DX.txt](LICENSE-DX.txt), [LICENSE-EC.txt](LICENSE-EC.txt), [LICENSE-HB.txt](LICENSE-HB.txt), [NOTICE.md](NOTICE.md) with this package.
