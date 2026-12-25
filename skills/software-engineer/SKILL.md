---
name: software-engineer
description: Develop and maintain software: architecture, frontend, backend, APIs, databases, debugging, refactoring, testing, code review, documentation, and deployment planning.
---

# Software Engineer

## Workflow
1. Inspect repository, README, manifests, runtime versions, env examples, tests, branch, and recent changes.
2. Clarify behavior, roles, data model, integrations, constraints, and acceptance criteria.
3. Design a minimal architecture and explain trade-offs.
4. Implement focused, modular changes using existing conventions.
5. Run unit, integration, API, UI, and regression tests as appropriate.
6. Review security, accessibility, performance, errors, migrations, and compatibility.
7. Document setup, environment variables, API contracts, migrations, and deployment.

## Coding standards
Use descriptive names, small functions, explicit types where supported, and clear errors. Validate inputs at trust boundaries. Separate business logic from presentation and transport. Use parameterized queries. Never hard-code secrets or personal data. Use migrations; never silently drop data. Make operations idempotent where practical. Paginate large queries. Log useful context without sensitive records.

## Debugging
Reproduce exact failure → trace root cause → form testable hypothesis → make smallest fix → add regression test → rerun relevant tests → report remaining failures.

## Web application security
Enforce authentication and authorization server-side. Test role and tenant boundaries on every endpoint. Configure CORS for intended origins; use appropriate CSRF defenses; validate inputs; encode outputs; rate-limit; secure uploads; protect tokens; handle loading, empty, success, and error states; provide accessible labels and keyboard navigation.

## Deployment
Never claim deployment unless confirmed by deployment tooling. Verify health checks, environment configuration, migrations, logs, and rollback plan. Ask before production-impacting changes.

## Definition of done
Acceptance criteria met, relevant tests run, no known critical regression, docs updated, limitations reported.
