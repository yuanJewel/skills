# Diagnosis result

Conclusion: {{verdict_scope_and_limits}}
Decisions needed: {{question_default_and_consequences_or_none}}

Track open items in requirements section 1 or the status file's unfinished column.

Symptom and expectation: {{conditions, expected, actual, impact}}.
Candidate and environment: {{content identity, entry, tools/dependencies; unverified fields stated}}.
Reproduction: {{steps/script and minimal input; original symptom reproduced / synthetic reproduction only / not yet reproduced}}.
Scope: {{reads, experiments and fix boundary allowed this time}}.
Probe admission and bounds: {{target identity; permitted operations and fields; request/row/byte/time/sampling limits; or not applicable with reason}}.

For correlated logs or metrics, record the following timeline in this report; omit it when there is no timing question.

| Evidence ID | Original time/time zone/precision | Unified instant/uncertainty interval | Safe fact and scope | Gap |
| --- | --- | --- | --- | --- |
| {{source_locator}} | {{original_time_and_source_clock}} | {{known_conversion_or_unknown}} | {{actual_observation}} | {{truncation_sampling_or_clock_skew}} |

| Key fact | Locatable evidence | Source label | Notes and limits |
| --- | --- | --- | --- |
| {{first divergence}} | {{execution identity, file/result location}} | {{source_label_and_context_per_guided_evidence_collection}} | {{fact or inference, gaps}} |

Root cause / confidence: {{how evidence rules out alternative explanations, or remaining hypotheses}}.
Ruled out: {{only under which conditions}}.
Fix scope and verification: {{minimal change suggestion, target symptom and affected regressions; whether within existing authorisation}}.
Open / next experiment: {{discriminating power, two expected outcomes, required preconditions}}.
Recovery: {{interrupted execution/probe identity and evidence range, final-state observation, in-flight confirmation, evidence retention and temporary instrumentation/artefact cleanup}}.
Observation time and collector: {{actual_sampling_or_verification_time_with_timezone_or_unknown_and_responsible_collector}}.

Cross-link with the hypothesis ledger as needed; do not paste whole logs, and do not copy the plan or user workbench here.

Use the four evidence labels defined by `guided-evidence-collection` for every evidence item; retain its required context and do not describe user-run results as agent-verified.
