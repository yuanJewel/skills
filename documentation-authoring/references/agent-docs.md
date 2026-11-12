# Agent documents

## 1. Common header

Each document starts with Belongs to / Writer / Covers / Conventions.
Belongs to locates the approved requirements version, details and status file.
Writer names the sole writer; the executor does not change decisions. Requirements take precedence on conflict; stop and report.
Covers gives one sentence per section. Conventions fixes anchor lookup, literal text and what this document does not do.

## 2. Executable item format

```markdown
### #{{n}} `{{path}}` ({{executor}}, batch {{batch}})

- Locate: {{anchor_text}}
- Change: {{required_outcome_constraints_and_implementation_discretion}}
- Check: `{{command}}` → {{literal_expected}}
- Stop if: {{condition}} → {{report_where}}
```

## 3. Rules

In filled documents write actual values, not placeholders.
Locate by anchor text, not line numbers.
Never write 'appropriate', 'related' or 'as needed' without the exact object.
Every check has a literal expectation.
Receipts go to the executor's own document section or report at the location fixed by the project contract,
with Received / Result / Evidence / Gaps / Stopped writing and times with timezone.
The project status writer records their state in the existing status file. These fields do not relocate a receipt or transfer the status file's write permission.
Consume implementation receipt fields from `task-implementation` and subtask receipt fields from `subtask-dispatch` without copying their templates.

## 4. Technical document

Use [technical](../assets/technical.md): verified facts E with source, check method and what they prove;
design decisions D with Q or requirement basis and rejected alternatives; interfaces I; file/module design P;
compatibility, failure and recovery F/K; unverified items and assumptions.
Every fact has a source and check method; every decision points back to requirements. Do not put execution step lists here.

## 5. Build document

Use [build](../assets/build.md): start conditions; batches and order; exact changes; checks after each batch; receipt location and fields; failure and recovery.
Use the executable item format for each change. Link to technical D for rationale; do not add rationale essays.
Keep exact replacement text only when the approved task constrains that literal text; leave routine implementation and wording choices to the implementer.
Keep approval, baseline, writable and forbidden files explicit. Recovery names the before-change copy and stop conditions.

## 6. Test document

Use [test](../assets/test.md): baseline; common script rules; checklist; report format; verification focus and security review.
Scripts are read-only, have an explicit location, and end with `RESULT PASS`, `RESULT FAIL` or `RESULT MANUAL`.
Each checklist entry names script, V, method and literal expectation. Failures return to the implementer; do not fix files while testing.

## 7. Acceptance document

Use [acceptance](../assets/acceptance.md): candidate and approved version; AC items mapped to G with evidence and pass criteria;
human steps; conclusion format and signer; after acceptance.
An acceptance conclusion is evidence, not the user's signature. Never sign on the user's behalf.

## 8. Delivery document

Use [delivery](../assets/delivery.md): prerequisites; AI trace audit; commit-message draft; changelog and README;
archive steps and stop points; recovery when signing is declined.
Every stop point says where to stop and the evidence that allows resumption. Perform Git or publishing operations only when this run explicitly authorises them.
