# D2 case study · Rule engine and upgrade recovery

## What the stage delivered

D2 added rule evaluation for synthetic observations and integrated the results into the application workflow. Rule calculation stayed separate from local state persistence. Codex checked calculation against fixed synthetic expectations and tested how the application preserved state across interrupted saves and restarts.

## What independent review found

The candidate could begin a local data upgrade after checking the current data without first preserving a verified recovery point. Routine backups could be older than the state being upgraded and could later be replaced by backup rotation.

The correction requires a validated recovery point that matches the current state before any upgrade writes. The application stops the upgrade if it cannot establish that recovery point. The point is retained separately from routine backup rotation.

## How the stage closed

1. Codex tested recovery without prior backups, with a stale routine backup, and across failures, restarts and backup rotation. The full Windows engineering regression reported **115 passing tests** on synthetic scenarios.
2. Independent review checked the corrected source and applicable engineering evidence.
3. The Owner accepted D2 with follow-up and authorized internal release. Independent verification confirmed that the released version matched the approved version. D2 closed on 9 December 2026.

[See the evidence scope](../docs/evidence-and-milestones.md) · [See each role's decision rights](../docs/human-ai-delivery.md)
