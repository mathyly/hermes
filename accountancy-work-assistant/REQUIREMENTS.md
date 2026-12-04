# Product and technical requirements

## User experience
Home: ranked next actions, especially top 1–3, with estimated duration/range, client/dossier, deadline, safe start date, priority explanation, dependencies and optional delegation. Show blocked tasks separately and suggest unblock actions. Show today's effective capacity, forecast workload, shortfall, and concrete responses. Proactive outlook highlights upcoming deadlines/leave, clients to contact and by when. Views for next weeks/months, historical workload and scenario simulations. Simple manual override/feedback (missing documents, urgent interruption, changed estimate), preserve current task where possible. No duplicated time tracking.

## Domain model
Client, portfolio, employee, role/skill, task template, task instance, activity, period, deadline (statutory/internal/derived), dependency, status/readiness, time entry, estimate with uncertainty/provenance, work schedule, absence, capacity allocation, fixed assignment, delegation permission, review/instruction overhead, recommendation, override and audit event. Use stable source IDs and tenant/office scoping. Keep planned work distinct from actual effort and completion. Source availability/permissions may vary.

## Forecast
Forecast recurring work per client/activity and fiscal period; consider seasonality, client complexity, growth, changed assignment, atypical entries and ad-hoc work. Start with robust median/quantile estimates and sensible fallback hierarchy; do not require LLM. Forecast total portfolio load separately from manager's own work, fixed delegated work, flexible delegation and retained review. Record uncertainty (e.g. 3h typical, range 2–4h) and provenance; avoid false precision. Estimate remaining work from task progress and historical comparable work, not simple subtraction alone. Track error over time and drift; avoid leakage when backtesting.

## Capacity and delegation
Work hours minus leave, public holidays, meetings, overhead and realistic interruption buffer (calibrate without double counting). Configurable work patterns and date windows. Maintain delegation matrix per person, task, competence, availability, max hours/percentage and office permissions. Fixed recurring work does not require repeated manual reassignment. Extra delegation requires verified availability or must be marked hypothetical. Shared inbookers' other obligations may be unknown. Account for briefing, review and corrections. Synthetic example: 4h delegated + 1h manager review = 4h colleague capacity and 1h manager capacity, not zero personal effort. Never assume capacity simply because a colleague exists.

## Priority and workflow
Jointly elicit rules with pilot; hard constraints vs soft preferences. Hard: statutory/approved internal deadlines, allowed assignments, availability, dependencies, readiness and required review. Soft: urgency (slack), impact on downstream work, expected effort, batching, context switching, schedule stability, client behavior, discretionary priorities. Deadline pressure changes dynamically. Work backwards using remaining duration, available working days, buffers and preceding steps; derive early client requests, preparatory milestones and review deadlines. Distinguish due date from latest safe start. If documents missing, rank the request/reminder or follow-up rather than the blocked work. Provide explicit infeasibility and options (move flexible work, delegate, adjust internal deadline with approval); never silently shift a statutory deadline.

## Replanning
Hourly cadence is a candidate, plus daily and significant events; exact cadence depends on source and rate limits. Reconcile source entries and status. Absence of time entry does not prove unfinished; time entry does not prove finished. Handle late registration, partial progress, duplicate entries, corrections and source outages. Mark stale data and retain last known recommendations as appropriate. Do not reshuffle in-progress tasks without material urgency. Audit why priorities changed; manual overrides and feedback should not automatically become unquestioned training truth.

## Example workflows (synthetic)
1. Leave during VAT period: forecast deficit, derive earlier client requests, schedule preparatory and review work, suggest delegation, flag residual deficit.
2. Task ranked first yesterday but no entry today: check task status/readiness; mark unknown if inconclusive, rerank based on updated slack.
3. Inbooker finishes preparation: unlock manager review and recalculate priority.
4. Client documents missing: recommend request or follow-up; schedule other feasible work.
5. Colleague capacity unknown: show conditional scenario, not confirmed delegation.
6. Unexpected urgent request: recalculate, preserve ongoing task unless justified, explain effects.
7. 165h demand vs 130h capacity: expose 35h deficit before review/delegation adjustments.

## Integration
Likely source Admin-IS (Syneton), exact product/version unknown. Explore Consult API and TaskFlow, Excel/CSV exports, source-specific mappings. Read-only least privilege; no source writes or emails in MVP. Secure credential storage, sync logs without payload leakage, rate limits and retries. API fields and endpoints require verification against authorized installation. Provider independence; Google Calendar optional future output, not core.

## Belgian fiscal calendar
Configurable and versioned; include VAT monthly/quarterly cycles, annual customer listing, personal/corporate income tax, advance payments, annual accounts and office-specific obligations where applicable. Verify authoritative dates per relevant year, entity, filing regime and exceptions; do not hardcode generic dates. Internal buffers and legal deadlines stored separately.

## Security and operations
Private development/production environment before real data. Pseudonymize exports, minimize data, least privilege, tenant/portfolio authorization, encryption in transit/at rest, secrets management, audit logs, retention/deletion, backups and restore tests. Review GDPR/legal basis, processor responsibilities and office confidentiality; permission to use data is not blanket permission to publish it or share it with third-party AI. No real data in source control. Deployment and stack TBD.

## Non-goals MVP
No replacement accounting system, automatic outbound customer communications, autonomous reassignment, compulsory manual scheduling, or external LLM requirement. Multi-user-ready architecture, single pilot initially.

## Validation
Deadline/availability constraints respected or explicitly infeasible; blocked tasks not offered as executable; status reconciliation correct; missing data represented honestly; delegation respects approved capacity; recommendations explainable; forecasts measured against actuals; user experience reduces planning effort. Agree quantitative targets after baseline measurement.
