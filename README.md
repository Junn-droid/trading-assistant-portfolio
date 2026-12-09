# Trading Assistant Portfolio

A product ownership and engineering delivery case study for a securities monitoring assistant. The product goal is to help a user maintain monitoring configurations and review relevant events while keeping investment and trading decisions with the user. This portfolio follows the work from initial requirements through two accepted engineering milestones.

## My role as Project Owner

I defined the product objective and capability boundaries, approved stage scope and significant decisions, and retained final authority for acceptance and release. I used AI in two roles. One supported requirements, system design, and independent review within the project. The other implemented changes, tested them, and delivered engineering evidence.

The first delivery milestone focused on reliable configuration and local state. An independent review found a gap in how an interrupted save was handled. The engineering agent corrected it and returned focused tests and regression evidence. After the revised candidate passed review, I accepted the stage with follow-up and authorized its internal release.

The second milestone added rule evaluation using synthetic observations. Independent review found a gap in recovery before an upgrade. After the engineering agent corrected it and the revised candidate passed review, I accepted D2 with follow-up and authorized its internal release. The released version was independently verified.

## Progress at a glance

| Milestone | Status | Evidence |
| --- | --- | --- |
| Project setup | Accepted and closed with follow-up | Approved requirements, architecture and governance baselines, plus a development readiness review |
| D1 · Engineering foundation | Accepted, internally released and closed with follow-up | Synthetic configuration and persistence workflows, Windows recovery tests, and a completed review and correction cycle |
| D2 · Rule engine | Accepted, internally released and closed with follow-up | Synthetic rule evaluation and state integration, validated recovery before upgrade, and independent release verification |

*Status verified on 9 December 2026. Test results are from synthetic engineering scenarios.*

- [Product and architecture](docs/product-and-architecture.md)
- [Human–AI delivery and stage gates](docs/human-ai-delivery.md)
- [D1 case study](case-studies/d1-engineering-foundation.md)
- [D2 case study](case-studies/d2-rule-engine.md)
- [Evidence and milestones](docs/evidence-and-milestones.md)
