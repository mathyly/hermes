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
