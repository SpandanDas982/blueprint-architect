# Documentation Package Templates

Use the sections that resolve real decisions. Keep all unapproved choices explicitly labeled as `Proposal` or `Open`.

## PROJECT.md

1. Product goal and why now
2. Users and stakeholders
3. In-scope outcomes
4. Non-goals and explicitly excluded scope
5. Constraints and existing context
6. Success criteria and measurable acceptance criteria
7. Assumptions, proposals, and unresolved decisions

## PRD.md

1. Problem statement
2. Personas and primary journeys
3. Functional requirements with identifiers
4. Non-functional requirements: security, privacy, performance, reliability, accessibility, operations
5. Data and integration requirements
6. Acceptance criteria mapped to requirements
7. Out of scope
8. Open decisions and conflicts

## ARCHITECTURE.md

1. Architecture goals and constraints
2. Context and trust-boundary diagram
3. Runtime/data-flow diagrams
4. Module map and ownership
5. Shared contracts and interfaces
6. Storage/data lifecycle and integrity model
7. Security model and threat considerations
8. Error handling, observability, deployment, and operational boundaries
9. Alternatives considered and decisions
10. Risks and unresolved decisions

## BUILD_PLAN.md

1. Product goal and release outcome
2. Team ownership and runtime architecture
3. Foundation/contract freeze: shared schemas, interfaces, fixtures, and baseline checks
4. Detailed build blocks, each containing:
   - purpose and owner;
   - prerequisites and dependencies;
   - module contracts and implementation boundaries;
   - test/verification approach;
   - explicit acceptance criteria;
   - risks and fallback.
5. Dependency graph and implementation order
6. Repository layout (create files when needed; do not scaffold empty modules)
7. Collaboration/Git strategy when relevant
8. Team acceptance checklist and release gate
9. Scope priorities: `P0 build`, `P1 stretch`, `P2 outside MVP`
10. Assumptions and unresolved decisions

## TEST_PLAN.md

1. Quality goals and risk priorities
2. Test layers: unit, integration, contract, security, end-to-end, manual/operational
3. Requirement-to-test traceability
4. Fixtures, fakes, test data, environments, and evidence handling
5. Key invalid, boundary, adversarial, concurrency, retry, recovery, and authorization cases
6. Non-functional checks and explicit performance/security limitations
7. CI checks, release gate, and evidence required to claim completion
8. Known gaps and follow-up decisions

## Cross-document decision register

| ID | Decision/question | Why it matters | Evidence | Options | Owner | Status |
|---|---|---|---|---|---|---|
| D-001 | `<question>` | `<correctness/security/scope impact>` | `<source or none>` | `<bounded options>` | `<person/role>` | `Open` |
