# {{task_title}} proposal and requirements

- Version: {{version}}; supersedes: {{previous_version_or_none}}
- Writer: {{sole_proposal_author}}
- Basis: {{request_sources}}
- Decision entry: this file; evidence and implementation detail are linked where needed.

## 1. Decisions needed

{{open_decision_count}} decisions; reply with `Q1:1`. Defaults are already written in.
Order and reason: {{blocking_order_and_dependencies}}. If none remain, write `None` and the one-sentence conclusion.

### Q1 {{title}} (default: 1)

**Overview:** {{one_sentence_question}}

**Detail:** {{facts_why_it_matters_and_dependencies}}

**Options**

1. {{option_one}}
   - Analysis: {{trade_off}}
   - Consequence: {{changes_to_documents_and_checks}}
2. {{option_two}}
   - Analysis: {{trade_off}}
   - Consequence: {{changes_to_documents_and_checks}}

### Good to know, no decision needed

{{facts_for_the_decider}}

## 2. Problem, scope and overall structure

### 2.1 Problem and desired result

{{current_problem_affected_users_desired_observable_result_and_reason}}

### 2.2 Scope

- Included: {{behaviour_data_actors_and_environments}}
- Excluded: {{adjacent_scope_and_impact}}

### 2.3 Result after the change

{{tree_or_components}}

### 2.4 Document set and tier

{{tier_documents_and_reason}}

## 3. Outline

### 3.1 Design outline

1. {{direction_or_boundary_point_requirement_basis_and_reason}}

### 3.2 External agreements and acceptance

| Agreement | Provider and consumer | Observable contract and failure meaning | Compatibility / recovery boundary |
| --- | --- | --- | --- |
| {{agreement_id}} | {{parties}} | {{inputs_outputs_authority_and_failure}} | {{old_consumers_transition_and_recovery_obligations}} |

| Requirement | Acceptance point | Observable expected result | Evidence method and prerequisite |
| --- | --- | --- | --- |
| {{requirement_id}} | {{acceptance_id}} | {{success_boundary_or_recovery_signal}} | {{what_to_observe_and_required_environment}} |

### 3.3 Execution outline

| Stage | Who | Does | Exit condition | Basis |
| --- | --- | --- | --- | --- |
| {{stage}} | {{executor}} | {{action}} | {{literal_exit_condition}} | {{proposal_section_or_upstream_contract}} |

## 4. Requirement details

Source: {{source}}; time: {{time_with_timezone}}.

> {{requester_text_verbatim}}

Append later instructions verbatim with their own source and time.

## 5. Facts, assumptions and settled decisions

| Item | Kind | Content | Source and applicable version | Effect if unresolved |
| --- | --- | --- | --- | --- |
| {{item_id}} | {{verified_fact_assumption_or_interpretation}} | {{content}} | {{evidence_location_and_version}} | {{dependent_decision_or_none}} |

| Decision | Answer (verbatim) | Source and time | Covered version and scope |
| --- | --- | --- | --- |
| {{decision_id}} | {{decider_words_verbatim}} | {{source_and_time}} | {{applicable_scope_and_conditions}} |

Detailed design references these decisions; implementation choices and live progress are kept outside this proposal.
