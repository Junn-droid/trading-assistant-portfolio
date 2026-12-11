# Delivery contract, independent review and engineering assurance

## A delivery gap found during product observation

The original candidate met the contract then in effect. During a demonstration, the Owner asked whether an event waiting for notification space would already appear in the daily review. That question exposed a gap between committed information and when the user could access it. The Owner approved a revised contract in which committed events become available in review independently of display. Eligible notifications can still be delivered after space becomes available, with separate presentation evidence.

## Corrective findings and review exit

| Finding | Correction and applicable verification |
| --- | --- |
| Evidence of actual notification presentation | Captured presentation evidence at the native rendering boundary and verified its subsequent durable confirmation. Tests exercised timing, interruptions and recovery. |
| Manual action after the original presentation condition expired | Preserved a valid confirmed manual action while rechecking its original context. Tests exercised stale context rejection and valid action after expiry. |
| Normal shutdown with presentation evidence awaiting confirmation | Completed the pending confirmation through the normal shutdown path. Reproduced the lost confirmation on the original candidate and retested the correction. |
| Concurrent replacement of accepted display-capacity evidence | Reproduced the lost evidence with controlled scheduling. Updated consumption ordering while keeping resource use bounded. Focused retests covered expiry, configuration changes, interruptions and backlog. |

The final corrective cycle was initially assessed as **pass with conditions**. Independent re-review cleared the remaining condition. The final synthetic demonstration layout received a focused review, and a separate release check verified the approved release identity.

## Performance and a test-tool finding

A window stopped responding during an isolated benchmark. Controlled reproduction showed how the harness could stop pumping the GUI after missing an enabled control and leave a worker running. Bounded waits and cleanup were verified, including a run that deliberately retained the harness timeout. The observation and reproduction support a test-tool finding. The available evidence did not establish a product deadlock.

| Selected same-host synthetic workload | Before | After |
| --- | ---: | ---: |
| Idle CPU with an empty list, one logical core basis | 17.71% | 2.08% |
| Isolated notification latency, P95 | 100.62 ms | 86.74 ms |
| Batched notification latency, P95 | 1,569.02 ms | 1,114.82 ms |
| Review filter latency, P95 | 182.56 ms | 124.24 ms |
| Private memory after sustained input and filtering | 38.65 MiB | 49.14 MiB |

The measurements come from a bounded comparison during D3, in a synthetic workload on one Windows host. The memory increase remains part of the record alongside latency and CPU improvements.

A separate paced test let the interface finish deferred cleanup between filter changes. Private memory measured 38.14 MiB before the revision and 37.87 MiB after it. The pacing differed from the concentrated workload above. Long-duration memory behavior, physical display transitions and target-device conditions remain follow-up. Recovery tests also leave open whether visual delivery occurs exactly once under all abrupt interruption conditions.

[D3 stage case](d3-alert-service-and-daily-review.md) · [Evidence and milestones](../docs/evidence-and-milestones.md)
