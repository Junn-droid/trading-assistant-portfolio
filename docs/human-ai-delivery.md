# Human–AI delivery and stage gates

The Project Owner and both AI roles worked from one approved baseline. A stage handoff identified its scope, the version to review, and the evidence expected at exit.

| Role | Responsibilities |
| --- | --- |
| Project Owner | Set product direction and capability boundaries. Approve scope, material decisions, final acceptance, and formal release. |
| ChatGPT Project | Support requirements and system design, prepare stage handoffs, and independently review engineering candidates within the project. |
| Codex | Implement the approved work, run tests and integration checks, correct findings within scope, and deliver a versioned candidate with evidence. |

The separation between implementation and review mattered in D1. The reviewer examined a specific candidate and raised a recovery concern. Codex corrected the issue and supplied evidence for the changed behavior. The reviewer assessed the revision before the Owner made the acceptance and release decisions.

In D2, independent review identified a gap before a local data upgrade. Codex corrected it and ran focused recovery checks and the full regression. The reviewer assessed the revised candidate and its evidence. The Owner accepted the stage with follow-up and authorized internal release, then the released version was independently verified.

## Stage gates

| Gate | What the project checked |
| --- | --- |
| G0 · Scope freeze | Authority, scope, prerequisites, and acceptance expectations |
| G1 · Implementation | Working behavior within the approved stage boundary |
| G2 · Testing | Applicable automated and synthetic scenarios, including failure paths |
| G3 · Code review | Design alignment, implementation boundaries, and error handling |
| G4 · Integration | Behavior through the application workflow and regression of earlier capabilities |
| G5 · Checkpoint | The candidate version, evidence, remaining risks, and handoff |
| G6 · Acceptance | Applicable scenario results for the Owner's stage acceptance decision |

Engineering self-review, independent candidate review, and the Owner's decision each have their own record. Formal release has a separate authorization tied to the reviewed version, followed by verification of the published version. This lets the project report an implemented or tested candidate while an acceptance or release decision is pending.

[See the milestones and evidence](evidence-and-milestones.md)
