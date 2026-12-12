# HealthSync: Triage Overlay Concept

HealthSync is an early concept for an offline-first, read-only triage-support
layer intended for low-connectivity clinical environments.

> **Project status:** this repository contains a concept document, not a
> working application. The scoring rules, clinical assumptions, integrations,
> offline transport, and performance claims described here are proposals; they
> have not been implemented or clinically validated. This project is not for
> patient-care decisions.

## Problem and direction

The concept explores how a separate interface could help staff review
structured observations without writing to a hospital information system.
Connectivity constraints motivate local-first workflows and careful,
store-and-forward synchronization. Any integration would need to respect
existing clinical systems and data-governance requirements.

## Proposed workflow

```mermaid
flowchart LR
    Source["Authorized clinical data source"]
    Review["Local review and triage-support interface"]
    Queue["Protected local queue"]
    Sync["Approved secure sync"]
    Staff["Qualified clinical staff"]
    Source -->|"Read-only, subject to approval"| Review
    Review --> Queue
    Queue -->|"When connectivity is available"| Sync
    Review --> Staff
```

This diagram describes a design direction only; these components are not
implemented in this repository.

## Ideas under exploration

- Combine objective observations with explicit red-flag review.
- Make prioritization explainable and keep human judgment central.
- Design for intermittent connectivity without silently losing records.
- Investigate compact data formats only if measurements demonstrate a real
  benefit.

No score thresholds, clinical recommendations, or data-transfer claims in this
repository should be treated as validated.

## Related repositories

- [HealthSync triage overlay](https://github.com/leepb-ai/intelligent-triage-overlay)
- [HealthSync research questionnaire](https://github.com/leepb-ai/healthsync-research)
- [HealthComm learning project](https://github.com/leepb-ai/MIT-Transfer-Project-2026)
