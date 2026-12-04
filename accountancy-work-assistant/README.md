# Accountancy Work Assistant

Status: concept / discovery — 2026-12-04. Temporary location in a public repository; this document uses generic roles and synthetic examples only.

## Product vision
A proactive, adaptive work-preparation assistant for a Belgian accountant/dossier manager with a recurring client portfolio. Start with one pilot user; design for eventual office-wide rollout. The application is not a time tracker, replacement accounting system or calendar. Existing records are evidence for forecasting and feedback, not the end product.

The main screen answers **What should I do now?** with a ranked, actionable list of tasks and reasons. The assistant anticipates capacity shortages, statutory and internal deadlines, blocked dossiers, missing client documents and leave; it recommends concrete actions before problems arise.

Example (synthetic): a week of leave overlaps a VAT period. Work backwards from filing deadlines, request documents earlier, schedule preparatory work and review, move flexible work, suggest additional delegation, and explicitly flag any remaining infeasibility.

## Core capabilities
- Historical workload analysis and forward forecast per client, dossier, activity and period.
- Available capacity per employee and time window, including work patterns, holidays, leave and realistic overhead.
- Dynamic priority engine, dependencies, safe start dates, derived deadlines and proactive actions.
- Delegation: distinguish fixed recurring assignments, optional transfers and retained review/instruction work.
- Continuous read-only synchronization with existing practice management systems, reforecasting and explainable reprioritization.
- Scenario simulation and workload views across days, weeks and months.
- Minimal manual effort; exception feedback and overrides rather than duplicate data entry.

## Documentation
- [AGENTS.md](AGENTS.md): coding-agent instructions.
- [PLANS.md](PLANS.md): phased master plan and acceptance gates.
- [REQUIREMENTS.md](REQUIREMENTS.md): detailed product and technical requirements.
- [RESEARCH.md](RESEARCH.md): competitive and open-source research backlog.
- [QUESTIONNAIRE.md](QUESTIONNAIRE.md): discovery interview.
- [DECISIONS.md](DECISIONS.md): decisions, assumptions and open items.

No implementation or actual integration has been validated yet. Never commit production customer or employee data, exports, credentials or private interview answers to this public repository. Move this folder to a separate private repository before processing real information.
