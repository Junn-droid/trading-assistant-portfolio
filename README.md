# Trading Assistant Portfolio

A product ownership and engineering delivery case study for a securities monitoring assistant. The product goal is to help a user maintain monitoring configurations and review relevant events while keeping investment and trading decisions with the user. This portfolio follows the work from initial requirements through three accepted engineering milestones.

## My role as Project Owner

I defined the product objective and capability boundaries, approved stage scope and significant decisions, and retained final authority for acceptance and release. I used AI in two roles. One supported requirements, system design, and independent review within the project. The other implemented changes, tested them, and delivered engineering evidence.

The first delivery milestone focused on reliable configuration and local state. An independent review found a gap in how an interrupted save was handled. The engineering agent corrected it and returned focused tests and regression evidence. After the revised candidate passed review, I accepted the stage with follow-up and authorized its internal release.

The second milestone added rule evaluation using synthetic observations. Independent review found a gap in recovery before an upgrade. After the engineering agent corrected it and the revised candidate passed review, I accepted D2 with follow-up and authorized its internal release. The released version was independently verified.

The third milestone brought those components into a desktop alert and daily review workflow. I used hands-on demonstrations to refine notification readability and screen occupancy over five iterations, revised when committed events appear in review, and approved a cross-module business change with historical data protection. I accepted D3 with follow-up and authorized the release after the corrective engineering and targeted review were complete.

## Progress at a glance

| Milestone | Status | Evidence |
| --- | --- | --- |
| Project setup | Accepted and closed with follow-up | Approved requirements, architecture and governance baselines, plus a development readiness review |
| D1 · Engineering foundation | Accepted, internally released and closed with follow-up | Synthetic configuration and persistence workflows, Windows recovery tests, and a completed review and correction cycle |
| D2 · Rule engine | Accepted, internally released and closed with follow-up | Synthetic rule evaluation and state integration, validated recovery before upgrade, and independent release verification |
| D3 · Alert service and daily review | Accepted with follow-up, internally released, independently verified, and formally closed with follow-up on 11 December 2026 | Native Windows demonstrations, five feedback-driven design iterations, recovery-tested data migration, and verified baseline supersession |

*D3 release and consolidated closeout were verified on 11 December 2026. Test results are from synthetic engineering scenarios.*

- [Product and architecture](docs/product-and-architecture.md)
- [Human–AI delivery and stage gates](docs/human-ai-delivery.md)
- [D1 case study](case-studies/d1-engineering-foundation.md)
- [D2 case study](case-studies/d2-rule-engine.md)
- [D3 stage case study](case-studies/d3-alert-service-and-daily-review.md)
- [Owner feedback and five design iterations](case-studies/d3-owner-driven-product-change.md)
- [Major business change across delivered components](case-studies/d3-cross-module-business-change.md)
- [Delivery contract, independent review and assurance](case-studies/d3-independent-review-and-assurance.md)
- [Evidence and milestones](docs/evidence-and-milestones.md)
