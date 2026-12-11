# Managing a major business change across previously delivered components

During D3, the Project Owner approved a material revision to a foundational calculation requirement. Impact assessment showed that the change affected configuration and persistence already delivered in D1, evaluation already delivered in D2, and the notification and review workflow under development in D3.

| Impact | Change control and verification |
| --- | --- |
| D1 · Configuration and persistence | Revised the configuration lifecycle and introduced a non-destructive data migration. Exercised recovery and checked historical configuration and event records in an upgrade from a synthetic store created by the prior program. |
| D2 · Evaluation | Updated the affected calculation behavior and retested existing evaluation and state sequences. |
| D3 · Presentation and delivery | Tested the revised business behavior through synthetic quotes, desktop notifications and review, alongside the existing delivery safeguards. |
| Acceptance and dependencies | Updated the affected business, architecture and acceptance specifications. Documented dependencies on a future trusted source and complete configuration editing without treating those as delivered capabilities. |

The team assessed interruptions at different points in migration, verified the recovery point and compared historical records after upgrade. Regression across the three involved components followed the focused migration and calculation checks. Independent review covered the new behavior, data protection and applicable specifications.

The Owner approved the final release and the business and technical baselines took effect through controlled supersession. Earlier D1 and D2 releases remain identifiable at their historical versions. This case records the impact analysis, dependency and configuration controls, and data protection required to change a previously delivered foundation.

[D3 stage case](d3-alert-service-and-daily-review.md) · [Evidence and milestones](../docs/evidence-and-milestones.md)
