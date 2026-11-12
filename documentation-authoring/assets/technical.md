# {{task_title}} technical

- Belongs to: {{requirements_path_and_approved_version}}; details: {{details_path}}; status: {{status_path}}
- Writer: {{designated_document_writer}}; executor: {{executor}}. Do not change decisions; requirements take precedence on conflict; stop and report.
- Covers: {{one_sentence_per_section}}
- Conventions: locate by anchor text; copy specified literals; {{document_exclusions}}.

## 1. Verified facts

| E | Fact | Source | Check method | Proves |
| --- | --- | --- | --- | --- |
| {{e_id}} | {{fact}} | {{source_and_version}} | {{method}} | {{supported_claim}} |

## 2. Design decisions and basis

| D | Decision | Basis Q or requirement | Rejected alternative |
| --- | --- | --- | --- |
| {{d_id}} | {{decision}} | {{q_or_r_id}} | {{alternative_and_reason}} |

## 3. Interfaces and contracts

{{i_ids_inputs_outputs_errors_versions_and_permissions}}

## 4. File and module design

| P | Path | Now | Design | Writer |
| --- | --- | --- | --- | --- |
| {{p_id}} | {{path}} | {{current_content}} | {{design}} | {{sole_writer}} |

## 5. Compatibility, failure and recovery

{{f_k_ids_compatibility_failure_conditions_and_recovery}}

## 6. Unverified items and assumptions

{{unverified_claims_evidence_needed_and_affected_items}}

No execution step lists; exact changes belong to the build document.
