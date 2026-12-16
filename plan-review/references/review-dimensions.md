# Review dimensions and evidence thresholds

Read the dimensions relevant to the change first; for each, ask "what input or failure would make the goal fail", not merely whether the section exists.

## Scope and reuse

Break the original requirements into observable behaviours and trace them to plan tasks and acceptance; conversely, check why each task is necessary.
A missing requirement mapping may be an omission or a reasonable implementation detail; judge against the goal.
If a new service, new dependency, full migration or maintenance regime exceeds the goal, point out the added cost and the approval gap.

## Feasibility and acceptance

Compare the proposed direction with constraints on cost, scale, compatibility and available capabilities.
Check that a reader can tell whether the outcome was achieved. For file and interface details use [design-review](../../design-review/SKILL.md).

## From observation to conclusion

`CONFIRMED` means the evidence suffices to confirm the fact stated in the item; `UNVERIFIED` means the original input or verification is still missing.
Neither automatically sets severity: a confirmed punctuation difference is not a blocker; an unknown key recovery capability may make the overall result pending evidence.

An issue must have: exact version and location, reproducible trigger, expectation, what the plan actually says, impact, evidence, minimal viable suggestion, necessary verification.
Try to disprove your own inference first; two models repeating the same assumption is not cross-validation.
After a fix, keep the original issue identity and verify the change's impact; do not hide unresolved items under new numbers.
