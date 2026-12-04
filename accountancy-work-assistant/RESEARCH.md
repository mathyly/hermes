# Research backlog

Status: prior conversation identified candidates; no demo, source-code audit, license validation or production API test has yet been performed. Verify current product claims and terms before relying on them.

## Commercial benchmarks
- Dayshape — https://dayshape.com/ — optimization, capacity, skills, allocation. Investigate Advise and permitted black-box scenarios. Request demo; public trial not confirmed.
- Motion — https://www.usemotion.com/ — dynamic priorities, automatic replanning, protected work and deadline risk. Check current trial and cancellation terms.
- Canopy — https://www.getcanopy.com/ — accounting workflows, Coworker/proactive follow-up, blocked work and missing client information. Confirm available demo/trial and features.
- AdminPulse — https://www.adminpulse.be/ — Belgian accounting practice management, fiscal workflows and planning; verify historical-duration forecasting limitations and trial.
- Karbon — https://karbonhq.com/ — accounting workflow, analytics, capacity and review bottlenecks. Developer docs candidate https://developers.karbonhq.com/.
- Admin-IS / Syneton — verify exact source product, Consult API and TaskFlow docs for authorized installation, export fields and permissions. Candidate API documentation URL from prior discussion: http://consultapi.syneton.be:2100/doc (unverified here; do not send credentials over HTTP). AdminPulse API is a distinct product; candidate https://developer.adminpulse.be/.

### Frontend audit (explicit deliverable)
For each product, inspect permitted trial/demo screens, screenshots and public materials. Record home dashboard, navigation, top-action ranking, reason labels, capacity visualization, time horizons, scenario controls, delegation, blocked tasks, alert design, manual input burden, accessibility and number of steps to finish key actions. Preserve evidence with dates and URLs. Compare patterns rather than copying protected UI assets. Design an original simple interface around next best action.

### Behavioral audit (explicit deliverable)
Use identical fictional scenario dataset: recurring VAT work, limited capacity, upcoming leave, missing docs, late registration, partial work, urgent interruption, colleague absent, skill mismatch, deadline impossible. Record input/output, stability, reasons, constraints and edge cases. Observe only via authorized access and published APIs; no proprietary source extraction or access-control circumvention.

## Open-source reuse candidates
- Google OR-Tools: https://github.com/google/or-tools — CP-SAT, Apache-2.0 candidate. Evaluate scheduling/constraint patterns.
- Timefold Solver: https://github.com/TimefoldAI/timefold-solver — planning, Apache-2.0 candidate; verify edition-specific licensing.
- Taskcheck: name identified in prior research, exact upstream URL not verified in this package; reportedly dynamic scheduling/AGPL-3.0. Locate canonical repository and verify claims.
- Scheduler: ambiguous name identified in prior research; reportedly React/Python/PostgreSQL/AGPL-3.0. Locate exact upstream before evaluation.
- Also assess maintained permissive UI component libraries and statistical forecasting tools; no stack selected yet.

For each: upstream URL, commit/tag, SPDX license and dependencies, maintenance, tests, setup, data contract, performance, security, feature fit, effort to adapt and token/time savings. AGPL may require providing corresponding source to interacting network users for modified covered software; legal review before adoption. Prefer permissive licenses for prospective closed commercial distribution. Public access to commercial UI does not imply source access or reuse rights.

## Output
Comparison matrix, permitted screenshot/UX notes, black-box test findings, verified open-source shortlist with license notes, build-vs-reuse recommendation and updated architecture decision log.


## Public repository research — 2026-12-04

Desk research only: repository descriptions, documentation and publicly stated licenses. No clone, installation, full source/dependency audit, benchmark or production readiness validation yet. No architecture choice is final.

| Candidate | Reusable capability | License / limitation | Priority |
|---|---|---|---|
| [FluidCalendar](https://github.com/dotnetfactory/fluid-calendar) | Complete self-hostable Motion-like calendar/task web application; automatic placement of tasks in free working hours, calendar integration, preferences and UI. Investigate its scheduler, data model and frontend components before writing our own. | MIT reported by [self-hosted project site](https://fluid.cowetacomputers.com/); confirm exact upstream license and dependencies at pinned revision. README explicitly warns of bugs/incomplete features and advises against production use. | High: prototype and selective reuse, not blind fork for production. |
| [Timefold Quickstarts](https://github.com/TimefoldAI/timefold-quickstarts) | Runnable Java/Quarkus examples: task assignment, employee scheduling, project job scheduling; employee availability, required skills, hard/soft constraints and balancing. Includes basic demo UIs. | Apache-2.0 quickstarts; community solver vs commercial features must be distinguished. Not a complete accounting portal. | High: test actual examples rather than build allocation from scratch. |
| [OR-Tools](https://github.com/google/or-tools) | CP-SAT optimization with Python, Java and C# APIs; model deadlines, capacity, dependencies, non-overlap and objectives. [Employee scheduling example](https://developers.google.com/optimization/scheduling/employee_scheduling). | Apache-2.0; domain model, explanation and UI still need integration. | High: compare directly against Timefold. |
| [Taskcheck](https://github.com/00sapo/taskcheck) | Simulates upcoming workdays in blocks, recalculates urgency, selects executable tasks that fit, retries when deadlines would be missed. Relevant to next-best-action and incremental rescheduling. | AGPL reported previously; verify LICENSE at pinned revision before copying/linking. Taskwarrior-based CLI, not a complete web portal. | High for behavior/algorithm evaluation; license gate before reuse. |
| [Fluxure](https://github.com/FluxureCalendar/Fluxure) | Greedy scheduling engine, deadline-driven tasks broken into blocks, focus time, schedule health score, SvelteKit/Express/PostgreSQL frontend/backend. | License and maintenance unverified; meeting scheduling explicitly not yet shipped. | Medium: compare scheduling and frontend patterns. |
| [Frappe Gantt](https://github.com/frappe/gantt) | Existing configurable timeline UI, dependencies, different timescales, exclusion of holidays/weekends. | Verify license at pinned version; visualization only, not an optimizer. | Medium: optional planning overview, not the default next-action screen. |
| [AutoCal](https://github.com/thomashahn623/AutoCal) | Task-to-calendar scheduling concept. | BSL 1.1, commercial use restrictions, early stage; smart replanning listed as planned. | Low: do not adopt without license/feature review. |

### Reuse-first proof of concept backlog
- [ ] Clone shortlisted repositories at documented revisions in an isolated environment; verify LICENSE, dependencies, maintenance, CI/tests and security; do not import confidential data.
- [ ] Run FluidCalendar locally and record its scheduler input/output, task lifecycle, frontend screenshots where permitted and modularity; estimate selective reuse versus full fork. Check whether core scheduler can be separated from calendar integrations.
- [ ] Run Timefold task-assigning, employee-scheduling and project-job-scheduling quickstarts; compare with an OR-Tools CP-SAT prototype on the same synthetic workload.
- [ ] Evaluate Taskcheck's urgency recalculation, chunking and deadline recovery; do not copy restricted code without licensing approval.
- [ ] Compare Fluxure's greedy scheduler and focus blocks; consider Frappe Gantt only if timeline view proves useful.
- [ ] Use a shared fixture: planned leave during VAT period, unavailable documents, early client reminders, dependencies, delegation skills and capacity, partial completion, urgent interruption and impossible deadline. Measure feasible deadlines, ranking stability, computation latency, explainability, integration effort and UX interaction burden.
- [ ] Evaluate historical-duration baselines/forecasting libraries and reusable UI components separately; these were not validated in this pass.
- [ ] Document selected component, version, license, rationale and gaps in DECISIONS.md before implementation. Preserve attribution and notices; assess commercial license compatibility.
- [ ] Build only the missing domain-specific pieces: authorized Admin-IS adapter, historical duration estimates, accounting-specific decision rules and backward deadlines, reconciliation/feedback loop, proactive recommendations and minimal next-action UX. This list is provisional pending prototype tests.
- [ ] Clarify the ambiguous Scheduler repository from the previous shortlist before considering it; do not guess its identity.

No historical office data has been analyzed yet. The final data-informed Word questionnaire remains gated on that analysis in PLANS.md.
