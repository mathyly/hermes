# Decision log — 2026-12-04

## Agreed direction
- One dossier-manager pilot with possible later office-wide expansion.
- Core = proactive next-best-action engine and closed feedback loop, not a time tracker or manual calendar.
- Dashboard first using fictional data; real ingestion later; provider-independent data model.
- Client/dossier/portfolio-centric workload; distinguish individual load, fixed delegated work, flexible transfers and retained review.
- Dynamic priorities and backwards planning from deadlines; leave scenario is a key acceptance test.
- Evaluate daily/hourly refresh from existing source, combining time records and task status where available.
- Jointly elicit decision tree/rules with pilot; keep questionnaire alongside master plan.
- Research phase before implementation: commercial demos/trials for both UX/frontend and backend behavior; permitted Dayshape black-box analysis; open-source reuse to reduce development effort and token costs.
- Design multi-user-ready, avoid unnecessary LLM reliance; optional language layer later.
- Temporary project subfolder in Hermes is public by explicit choice; generic documentation only. Move to private repository before real data.

## Proposed, not finalized
Statistical forecasting + rules + constraint solver (OR-Tools CP-SAT candidate); local/controlled execution, read-only API, 24 months anonymized historical export if available. Stable planning, confidence intervals, audit log, shadow pilot. Exact stack, thresholds, cadence and rollout model undecided.

## Assumptions requiring validation
Likely source Admin-IS (name/version/modules unconfirmed); potential Consult API and TaskFlow. Inbookers may have recurring client assignments and work independently; manager can see completion, probably not their actual hours. Shared staff availability and extra delegation rights unknown. Source records may lag actual work. Do not assume all data is accessible or that managerial permission covers every processing purpose.

## Open items
Complete questionnaire; validate data and legal access; run frontend demos and black-box benchmark; identify canonical Taskcheck/Scheduler repos and licenses; choose engine and UI stack; agree success metrics and safe deadlines; select private deployment/storage and review security. No implementation, live integration or competitor demo completed.
