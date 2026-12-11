# Evidence and milestones

## Milestone record

| Milestone | Verified status | What was demonstrated |
| --- | --- | --- |
| Project setup | Owner accepted and formally closed with follow-up | A versioned business and architecture baseline, delivery governance, and readiness for the first implementation stage |
| D1 · Engineering foundation | Owner accepted, internally released and formally closed with follow-up | Synthetic configuration and persistence workflows, a completed correction and independent re-review, and verification of the released version |
| D2 · Rule engine | Owner accepted, internally released and formally closed with follow-up on 9 December 2026 | Synthetic rule evaluation and state integration, pre-upgrade recovery protection, independent re-review and release verification |
| D3 · Alert service and daily review | Owner accepted with follow-up, internally released and independently verified on 11 December 2026 | Windows product demonstration, controlled migration and baseline supersession, candidate and release verification. Consolidated closeout in progress |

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

## Selected D3 evidence

| Evidence | Result and scope |
| --- | --- |
| Native Windows synthetic regression | 175 checks passed on the underlying engineering candidate. The final display-only increment passed targeted checks at two scale settings and a focused independent review. |
| High-DPI targeted verification | 24 checks passed with one deselected on the independently reviewed engineering candidate. This coverage overlaps the regression evidence. The final display-only increment was verified separately at two scaling settings. |
| Historical data and migration | A synthetic data store created with the prior program was upgraded. Historical records and recovery protections were checked, including interrupted and completed upgrades. |
| Independent review | Four findings are tracked with corrections and retests. The final targeted condition was cleared after deterministic reproduction and independent re-review. |
| Owner acceptance and release | Accepted with follow-up. The authorized internal release and updated baselines were independently verified. |
| Measurement limits | Single-host synthetic timings, simulated scaling and bounded runs. Longer-duration operation, physical display transitions, target-device conditions and concurrent use with a brokerage client remain follow-up. |

[Read the D3 stage and follow-up record](../case-studies/d3-alert-service-and-daily-review.md).

## Portfolio updates

Update this record when verified evidence changes the status, supports a new claim or corrects an existing one. Record engineering tests, independent review, Owner acceptance, formal release and closeout at their actual milestones. Routine sanitized updates use the existing disclosure delegation. Changes that exceed the approved disclosure scope require separate review and authorization.
