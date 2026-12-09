# Evidence and milestones

## Milestone record

| Milestone | Verified status | What was demonstrated |
| --- | --- | --- |
| Project setup | Owner accepted and formally closed with follow-up | A versioned business and architecture baseline, delivery governance, and readiness for the first implementation stage |
| D1 · Engineering foundation | Owner accepted, internally released and formally closed with follow-up | Synthetic configuration and persistence workflows, a completed correction and independent re-review, and verification of the released version |
| D2 · Rule engine | Owner accepted, internally released and formally closed with follow-up on 9 December 2026 | Synthetic rule evaluation and state integration, pre-upgrade recovery protection, independent re-review and release verification |

## Selected D1 evidence

| Check | Recorded result | Scope |
| --- | --- | --- |
| Full engineering regression | 54 passed after correction | Synthetic scenarios in the Windows engineering environment |
| Application integration | 44 passed | Application entry points for configuration and recovery. Coverage overlaps the full regression run |
| Cross-session ownership and recovery | Passed | A competing Windows session was refused ownership, then obtained it after abnormal exit and verified persisted synthetic state |
| Independent delta review | Passed | Review of the revised candidate and applicable engineering evidence |
| Owner acceptance and internal release | Accepted with follow-up, released, and verified | Acceptance and release applied to the reviewed D1 version |

## Selected D2 evidence

| Check | Recorded result | Scope |
| --- | --- | --- |
| Full engineering regression | 115 passed after correction | Synthetic scenarios in the Windows engineering environment, including earlier foundation behavior |
| Targeted upgrade and recovery checks | 17 passed | Recovery point validation, interruption and restart behavior, and retention during backup rotation |
| Application integration | 31 passed | Synthetic workflows through the application entry points |
| Independent review of the correction | Passed | Review of the changed source and applicable engineering evidence |
| Owner acceptance | Accepted with follow-up | Owner decision applied to the reviewed D2 version |
| Formal release and independent verification | Released internally and independently verified | Verification checked that the version released internally matched the approved version |

The targeted and integration checks overlap with the full regression. [Read the D2 case study](../case-studies/d2-rule-engine.md).

## Portfolio updates

Update this record when a stage status changes on verified evidence, a new result materially supports a portfolio claim, or a published statement needs correction. Keep engineering test completion, independent review, Owner acceptance, and formal release as separate statuses. Review the wording and evidence scope before each public update and obtain Owner approval for the proposed public revision.
