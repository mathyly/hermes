# Agent instructions

Read README.md, PLANS.md, REQUIREMENTS.md and DECISIONS.md before changes. Read RESEARCH.md and QUESTIONNAIRE.md when working on discovery. Treat this folder as an independent project; do not modify surrounding Hermes files.

- Primary product goal: next-best-action recommendations and proactive preparation, not another manual planning tool.
- Do not start implementing until the requested discovery/research gate has been reviewed. Use synthetic fixtures for any prototype.
- Prefer existing maintained permissively licensed components over generating redundant code. Record exact upstream repository, revision, license, obligations, tests and suitability before adopting. Do not copy proprietary source or AGPL code without an explicit licensing decision.
- Keep core forecast, business rules and optimization deterministic/testable where possible. No LLM required; optional explanation layer only, with no confidential data sent externally without explicit authorization and review.
- Build provider-independent data contracts and read-only connectors. Never infer task completion solely from time registration or absence of a registration.
- Preserve manual overrides and explain every material recommendation; avoid interrupting in-progress work without clear reason. Separate confirmed facts, estimates and unknowns.
- Design multi-user boundaries, role-based permissions, data minimization and auditability from the beginning. Do not upload real data, secrets, or identifiable employee/client details here.
- Keep changes small, update decision log and requirements when decisions change, and add tests for deadline conflicts, missing data, overcapacity and delegation. Ask for unresolved business rules rather than silently inventing them.
- Documentation in this package is a working specification; implementation stack and thresholds are proposals, not commitments. No network access or production writes without authorization.
