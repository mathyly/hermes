# Master plan

## Phase 0 — Discovery, historical data analysis and decision rules
- [ ] Confirm exact source software/version/modules, permissions, export/API capability and fields. Validate authority, confidentiality, GDPR obligations and retention with the office.
- [ ] Obtain an authorized, minimized historical export in a private environment (target 24 months if available). Apply the profiling criteria in Phase 3. Never store real client or employee data in this public repository.
- [ ] Analyze historical time registrations, recurring work, dossier/activity durations, workload distribution, seasonal peaks, delays and possible bottlenecks. Separate verified findings from hypotheses; do not infer completion or causes from missing time registrations alone.
- [ ] **Only after the historical analysis is complete:** prepare a comprehensive Word (.docx) interview questionnaire for the pilot dossier manager. Use QUESTIONNAIRE.md only as a preliminary question bank. Base questions on observed patterns, anomalies and unresolved decisions; include multiple-choice options, 'not applicable / don't know', and room for explanation. Use anonymized examples and keep the document private if it contains office-specific findings.
- [ ] Interview the pilot dossier manager using that data-informed questionnaire; map current workflow, portfolio ownership, fixed and flexible delegation, fiscal deadlines, document chasing, review stages and exceptions. Focus on why patterns occur and which decisions the system should make, rather than asking for facts already established by the data.
- [ ] Translate the validated answers into a jointly approved decision tree / rule matrix with hard constraints, dynamic urgency and soft preferences. Work through real-world scenarios without publishing confidential details.
- Gate: historical analysis completed and documented, tailored Word questionnaire completed and reviewed, agreed workflow map, data inventory, explicit unresolved assumptions and measurable pilot goals. Do not treat the preliminary questionnaire as final or proceed to implementation of decision rules before validation.

## Phase 1 — Competitive research and component reuse (before implementation)
- Test available trials/demos of Dayshape, Motion, Canopy, AdminPulse and optionally Karbon. Use fictional data only. Capture permitted screenshots and document user journeys, layout, interactions, warnings, prioritization, delegation and planning views.
- Perform permitted black-box tests: approaching deadline, leave, missing documents, shared staff availability, completion, late registration, changed capacity and infeasible plan. Infer behavior, not proprietary implementation; do not bypass access controls.
- Audit open-source forecasting/scheduling/UI components: OR-Tools, Timefold, Taskcheck and Scheduler candidates. Confirm repository identity, license, maintenance, tests, architecture, fit and integration effort. Prefer permissive code for potential closed commercial rollout.
- Compare build vs reuse vs buy; record evidence, limitations, estimated development effort and token savings (not assumed).
- Gate: documented frontend/UX benchmark, algorithm comparison, reusable component shortlist and licensing decision.

## Phase 2 — Portal-first prototype with synthetic data
- Build a clickable, minimal dashboard centered on 'Wat moet ik nu doen?' and ranked actions; show reason, duration, deadlines, blockers and delegation.
- Add workload outlook (week/month), capacity/leave input, delegation matrix, scenario simulation and proactivity panel. Avoid duplicate entry and overwhelming notifications.
- Validate interaction with pilot before real integration; define universal data model and stable connector interface alongside prototype.
- Gate: pilot can identify the next action quickly without planning manually; UX accepted.

## Phase 3 — Production data and ingestion
- Reuse the approved, minimized historical export obtained during Phase 0; extend it if necessary (target 24 months if available, two annual cycles). Include date, duration, pseudonymous client/dossier, activity, employee role and period where present. Profile missing values, duplicates, inconsistent labels, late updates and historical changes.
- Prefer authorized read-only API, with incremental sync, reconciliation, idempotency and source provenance. Keep manual CSV/Excel import fallback and separate connector mapping.
- Confirm availability of task status, dependencies, planned deadlines, assigned staff and capacity. Do not infer missing permissions or unavailable hours.
- Gate: data quality report, verified source-to-model mapping and secure private environment. No real data in this public repo.

## Phase 4 — Engine
- Forecast durations using robust historical baselines per client/activity/period; fallback to group statistics and explicit estimates; quantify uncertainty and validate against time-ordered holdout data.
- Implement hard rules (deadlines, readiness, skills, availability) and soft objectives (urgency, stability, batching, work preferences, balanced load).
- Backward scheduling from legal/internal deadlines with client request, intake, preparatory and review milestones; dynamic safe start dates.
- Optimize allocation and delegation under capacity constraints; consider OR-Tools CP-SAT or alternative selected in phase 1. Explicitly report infeasibility and minimum shortfall rather than violating constraints silently.
- Closed loop: hourly/daily sync, reconcile completed/blocked/partial work, update remaining effort, re-rank tasks, issue explanations and retain override/audit trail.
- Gate: synthetic and retrospective scenario tests, calibrated forecast, explainable recommendations and no hidden deadline violations.

## Phase 5 — Pilot and validation
- Start in shadow/advisory mode; no automatic customer contact, reassignment or source edits. User retains control.
- Compare suggested vs actual tasks, missed deadlines, forecast error, time spent planning, avoidable overload, and useful vs noisy alerts. Collect optional low-friction feedback.
- Tune buffers, priorities and cadence with pilot; investigate exceptions rather than learning undesirable habits blindly.
- Gate: agreed acceptance metrics met, secure operational review, pilot sign-off.

## Phase 6 — Office rollout
- Validate shared capacity and portfolio access across employees; enforce RBAC, isolation, assignment/approval rules and concurrent updates.
- Add onboarding/configurable fiscal calendars, connectors and templates, monitoring, backup/restore, retention and support.
- Assess commercial licensing, deployment and contractual arrangements before external rollout.
- All phases remain proposals until confirmed; no code or real data has been processed.
