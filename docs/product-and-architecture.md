# Product and architecture

The product goal is to help a user maintain a set of securities to monitor and review relevant changes. Routine monitoring should preserve the user's intended configuration across saves and restarts. The product boundary ends at information for human review. The user retains responsibility for investment decisions and trading actions.

## From user need to acceptance evidence

| User need | Engineering requirement | Validation in D1 |
| --- | --- | --- |
| Preserve the last confirmed configuration | Treat confirmation as an atomic change and preserve the prior state when a change is canceled or fails validation | Synthetic save, cancel, invalid-change, and reopen scenarios through the application workflow |
| Trust the state after a restart or interrupted save | Establish the durable result before resuming operations that depend on it | Interruptions at different points in a change, followed by reconciliation or reopening and state verification |
| Avoid conflicting writes to local state | Allow one application instance to own writes to the same local environment | Windows process and cross-session checks for contention, abnormal exit, and ownership recovery |

## System boundaries

D1 established the coordination and persistence foundation. D2 added rule evaluation and application state integration using synthetic observations. It also established a verified local recovery point before an upgrade can change stored data.

```mermaid
flowchart LR
    Config["Synthetic monitoring configuration"] --> App["Application coordination · D1"]
    App --> State["Local state and recovery · D1"]
    Input["Synthetic observations · D2"] --> App
    App --> Rules["Rule evaluation · D2"]
    Rules --> App
    App --> Result["Synthetic evaluation results · D2"]
```

The design keeps rule calculation separate from state persistence. Calculation can be checked against fixed synthetic expectations. Application-level tests then cover how results and state behave when data changes, a save is interrupted, or the application reopens. The recovery evidence covers process interruptions and recovery from validated local backups in the tested environment.

[Read the D1 case study](../case-studies/d1-engineering-foundation.md) · [Read the D2 case study](../case-studies/d2-rule-engine.md)
