# E2E evidence

Conclusion: {{verdict_scope_and_limits}}
Decisions needed: {{question_default_and_consequences_or_none}}

Track open items in requirements section 1 or the status file's unfinished column.

Goal and independent expectations: {{critical journey, rejection/failure, browser-specific conditions}}.
Candidate/environment: {{allowed addresses, front-end/back-end artefacts, Node/Playwright/runner/browser versions}}.
Level of proof: {{browser + mocked API/real local chain; stubs and the boundaries that cannot be proven}}.

| Scenario ID/browser | shard/worker/attempt | Synthetic identity/data | Expected | Actual final state/evidence |
| --- | --- | --- | --- | --- |
| {{stable ID}} | {{execution identity}} | {{namespace}} | {{observable result}} | {{passed/failed/blocked/not run; original failure kept}} |

Full set/missing shards/duplicates: {{selected set, filters and merge verification}}.
Waits/failure attribution: {{specific condition, timeout and the network/business distinction}}.
Resource record: {{context/browser, service handles/ports, data, output paths, owner and cleanup result}}.
Evidence retention: {{necessary trace/screenshots/logs; all synthetic, handling of sensitive fields}}.
Recovery/in-flight: {{still-valid shards, unknown handles, cleanup failures and follow-up responsibility}}.
Scope limits: {{unverified browsers/real backend/real external events, and what this cannot substitute for}}.
