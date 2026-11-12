# {{task_title}} test

- Belongs to: {{requirements_path_and_approved_version}}; details: {{details_path}}; status: {{status_path}}
- Writer: {{designated_document_writer}}; executor: {{executor}}. Do not change decisions; requirements take precedence on conflict; stop and report.
- Covers: {{one_sentence_per_section}}
- Conventions: locate by anchor text; copy specified literals; {{document_exclusions}}.

## 1. Baseline

| Key | Command | Purpose | Record format |
| --- | --- | --- | --- |
| {{baseline_key}} | {{command}} | {{purpose}} | {{record_format}} |

## 2. Common script rules

Read-only scripts at {{script_locations}}; the last line is `RESULT PASS`, `RESULT FAIL` or `RESULT MANUAL`.
{{input_roots_and_execution_constraints}}

## 3. Checklist

| Script | V | Method | Literal expectation |
| --- | --- | --- | --- |
| {{script}} | {{v_id}} | {{method}} | {{literal_expected}} |

## 4. Report format

{{report_location_candidate_inputs_commands_expected_actual_and_gaps}}
Receipt: Received / Result / Evidence / Gaps / Stopped writing, with times and timezone.

## 5. Verification focus and security review

{{verification_targets_and_security_review_conditions}}
Return failures to the implementer; do not fix the reviewed files.
