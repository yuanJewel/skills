---
name: coding-conventions
description: When implementing or reviewing code, apply the project's conventions and explain relevant trade-offs. Avoid unrelated reformatting.
metadata:
  version: "0.1.3"
---

# Choose and apply code conventions

Check applicable configuration, written guidance and comparable maintained call sites. Where they disagree, identify which rule governs the changed path.

Trace names, types and errors to their callers. Preserve public behaviour, ownership and failure semantics. Explain exceptions through a concrete correctness or maintenance cost.

Compare the final diff with the intended scope and run relevant checks. Distinguish a demonstrated defect from a style preference.

## Guidance

- [comments and exceptions](references/comments-and-exceptions.md)
- [naming boundaries errors](references/naming-boundaries-errors.md)

## Examples and templates

- [convention review](assets/convention-review.md)

## Sources

[Source record](../THIRD_PARTY_NOTICES.md#coding-conventions). Keep [LICENSE-EC.txt](LICENSE-EC.txt) with this package.
