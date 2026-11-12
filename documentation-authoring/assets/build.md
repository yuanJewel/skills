# {{task_title}} build

- Belongs to: {{requirements_path_and_approved_version}}; details: {{details_path}}; status: {{status_path}}
- Writer: {{designated_document_writer}}; executor: {{executor}}. Do not change decisions; requirements take precedence on conflict; stop and report.
- Covers: {{one_sentence_per_section}}
- Conventions: locate by anchor text; copy specified literals; {{document_exclusions}}.

## 1. Start conditions

- Approved version: {{requirements_version_and_approval_source}}
- Baseline: {{candidate_identity}}
- Writable files: {{exact_paths_and_sole_writer}}
- Forbidden files: {{exact_exclusions}}

## 2. Batches and order

{{batch_dependencies_and_order}}

## 3. Exact changes

### #{{n}} `{{path}}` ({{executor}}, batch {{batch}})

- Locate: {{anchor_text}}
- Change: {{exact_change_or_verbatim_replacement_block}}
- Check: `{{command}}` → {{literal_expected}}
- Stop if: {{condition}} → {{report_where}}

Rationale: {{technical_d_id_and_location}}.

## 4. Checks after each batch

{{commands_and_literal_expectations}}

## 5. Receipt

Location: {{executor_own_report_or_section_per_project_contract}}.
Use implementation receipt fields from `task-implementation` and receipt rules from `documentation-authoring`:
Received / Result / Evidence / Gaps / Stopped writing, with times and timezone.

## 6. Failure and recovery

{{before_change_copy_location_stop_conditions_and_recovery_actions}}
