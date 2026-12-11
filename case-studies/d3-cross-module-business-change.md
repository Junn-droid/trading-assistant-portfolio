# Managing a major business change across previously delivered components

During D3, the Project Owner approved a material revision to a foundational calculation requirement. Impact assessment showed that the change affected configuration and persistence already delivered in D1, evaluation already delivered in D2, and the notification and review workflow under development in D3.

| Impact | Change control and verification |
| --- | --- |
| D1 · Configuration and persistence | Revised the configuration lifecycle and introduced a non-destructive data migration. Exercised recovery and checked historical configuration and event records in an upgrade from a synthetic store created by the prior program. |
| D2 · Evaluation | Updated the affected calculation behavior and retested existing evaluation and state sequences. |
| D3 · Presentation and delivery | Tested the revised business behavior through synthetic quotes, desktop notifications and review, alongside the existing delivery safeguards. |
| Acceptance and dependencies | Updated the affected business, architecture and acceptance specifications. Documented dependencies on a future trusted source and complete configuration editing without treating those as delivered capabilities. |

The engineering agent debugged the upgrade using synthetic data created by the prior application. An interruption before the migration committed preserved the original state. An interruption after commit was followed by a reopen and a comparison of historical records. The prior application refused to open the upgraded store, confirming that any return to the earlier version would require a verified recovery point and a review of data written since the upgrade. Tests then checked the calculation and reran regression across all three components. The same delivery batch also carried a separately tracked concurrency correction, which was reproduced, fixed and independently rechecked.

The Owner accepted D3 with follow-up and approved the formal internal release. Independent release verification confirmed the authorized version before the revised business and technical baselines took effect. D1 and D2 remained closed, with their historical release versions intact.

| Role | Contribution |
| --- | --- |
| Project Owner | Approved the business change and its scope, decided final acceptance and authorized release. |
| Technical Advisor | Helped assess cross-module impacts and future dependencies, independently reviewed the migration and regression evidence, and verified the released baselines. |
| Engineering Execution Agent | Updated the affected configuration, evaluation, delivery interfaces and acceptance records. Implemented the migration, exercised failure and recovery paths, and retained verification evidence. |

[D3 stage case](d3-alert-service-and-daily-review.md) · [Evidence and milestones](../docs/evidence-and-milestones.md)
