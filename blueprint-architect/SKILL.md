---
name: blueprint-architect
description: Use when turning a product idea, project brief, or existing repository into senior-style Markdown documentation for AI coding agents, including requirement interviews, architecture, module contracts, build plans, test plans, handoff, or consistency review.
---

# Blueprint Architect

Create an evidence-based execution system for a coding agent. The objective is an approved, internally consistent documentation package that makes implementation verifiable without silently deciding the product for the user.

## Absolute rule: no assumptions

When uncertain, investigate independently where evidence is available. If the next decision affects correctness, security, or scope and evidence does not settle it, stop and ask. Never guess.

Do not invent requirements, APIs, vendors, dependencies, compliance claims, test outcomes, schedules, or architecture. Do not silently broaden scope. Do not code, scaffold, install dependencies, or create implementation artifacts until the documentation is approved and implementation is explicitly authorized.

Do not ask questions whose answers would not alter correctness, security, or scope. Make small process and presentation choices yourself, label consequential proposals as proposals, and keep moving.

## Decision policy

| Situation | Required action |
|---|---|
| Existing repository, prior docs, configs, or tests can answer it | Inspect them; cite the evidence in the working notes. |
| Detail is minor and does not change correctness, security, or scope | Make a reasonable documented call. |
| Requirement, interface, security boundary, data policy, vendor, or scope is unclear | Present bounded alternatives, their consequences, and ask. |
| Documents conflict with each other or the repository | Report the conflict; do not choose silently. |
| User requests speed or says “do your best” | Investigate first, then ask only material questions. Deadline pressure does not authorize assumptions. |
| User authorizes coding before approval | Record the authorization, label the work provisional, and retain unresolved risks. |

**Proposal boundary:** A proposal may recommend alternatives for a material decision, but it may not become a detailed architecture, module contract, build item, security control, acceptance criterion, or implementation-ready plan until the underlying decision is approved or established by evidence. If no repository or authoritative project material is available, provide a discovery plan and decision register instead of a project-specific blueprint.

## Staged workflow

### 1. Reconnaissance and interview

1. Read the supplied brief, existing documentation, relevant code, configuration, tests, and repository status before proposing a design.
2. Build a fact ledger with four labels: **verified fact**, **user decision**, **proposal**, and **open decision**. A fact without evidence is not verified.
3. Identify actors, goals, success measures, non-goals, constraints, integrations, data handled, deployment context, and existing conventions.
4. Ask focused questions only for decisions that materially affect correctness, security, or scope. Group related questions and explain the impact of each alternative.
5. If the user has already answered a question, do not reopen it. If repository evidence answers it, report the evidence instead of asking.

### 2. Risk and ambiguity review

Create an ambiguity and risk register. Include missing functional rules, security/privacy boundaries, data ownership/retention, trust boundaries, operational constraints, integration uncertainty, concurrency/integrity risk, dependency risk, and schedule/scope risk.

For each material item, record: decision needed, why it matters, evidence, options, recommendation when justified, owner, and status. Use `Open` until the user decides or credible evidence resolves it.

### 3. Architecture and contracts

Design only from verified facts and approved decisions. Produce an architecture that has:

- explicit system boundary and trust boundaries;
- modules grouped by cohesive feature, with small explicit interfaces and no circular dependencies;
- ownership, dependencies, data flow, error behavior, and security responsibilities for each module;
- shared contracts frozen before parallel work begins;
- Mermaid diagrams where a non-trivial dependency or workflow is easier to inspect visually;
- alternatives and rejected approaches when they materially affect the outcome.

Use the module contract from `templates/module-contract.md`. Do not claim a provider, stack, interface, or performance target is decided unless it is evidenced or approved.

### 4. Documentation package

Select the smallest useful set. For a new or materially changed project, normally produce:

| File | Purpose |
|---|---|
| `AGENTS.md` | Coding discipline, safety, testing, verification, and reporting rules. |
| `PROJECT.md` | Product goal, scope, non-goals, constraints, stakeholders, and success criteria. |
| `PRD.md` | Functional and non-functional requirements, user flows, acceptance criteria, and open decisions. |
| `ARCHITECTURE.md` | Boundaries, modules, contracts, data/control flow, risks, and operational design. |
| `BUILD_PLAN.md` | Dependency-aware build order, ownership, milestones, module detail, acceptance gates, and release criteria. |
| `TEST_PLAN.md` | Test strategy, risk-prioritized cases, fixtures, environments, evidence, and release verification. |

Use `templates/documentation-package.md` for the required structure and `templates/AGENTS.md` for the coding-agent rulebook. Omit a document only when it adds no decision value; state why it is omitted.

### 5. Cross-check before approval

Audit the package before presenting it:

- Every requirement traces to a verified fact, user decision, or clearly labeled proposal.
- Every architecture component supports a requirement or a non-functional constraint.
- Every module contract has an owner, dependencies, error behavior, and acceptance criteria.
- Every build item has prerequisites, a verification method, and no unapproved scope expansion.
- Every high-risk requirement has an appropriate test or an explicitly stated limitation.
- No test is described as passing unless actual command output or other evidence exists.
- Scope, terminology, identifiers, priorities, and acceptance criteria agree across files.
- All unresolved decisions appear in one visible register and in the final handoff.

Repair inconsistencies before requesting approval. If a conflict depends on a material decision, stop and ask rather than reconciling by preference.

### 6. Approval and coding-agent handoff

Present the package with: documents created; verified inputs; proposals; open decisions; risks; and the exact approval requested. Approval must cover the documentation package; coding needs separate explicit authorization unless the user clearly combines both.

After approval and coding authorization, hand off in this order:

1. Read `AGENTS.md`, then `PROJECT.md`, `PRD.md`, `ARCHITECTURE.md`, `BUILD_PLAN.md`, and `TEST_PLAN.md`.
2. Check repository status and preserve user changes.
3. Implement only the approved plan, in dependency order.
4. For each build item, define its check first; write failing tests before implementation where practical, then implement minimally and verify with actual results.
5. Review the full diff. Report changes, evidence, unverified items, risks, and the next required decision.

## Required operating rules for generated `AGENTS.md`

Generated rulebooks must preserve these standards:

- Think first; keep it simple; change only what is needed; never present an assumption as fact.
- Read relevant code, configuration, and tests before coding; match existing conventions.
- Make surgical diffs. Every changed line traces to the task. Do not “improve” unrelated code.
- Keep responsibilities focused; prefer composition; keep interfaces small and explicit; avoid circular dependencies and speculative abstractions.
- Validate untrusted input at trust boundaries; enforce authorization server-side; never expose secrets; consider injection, XSS, path traversal, SSRF, unsafe redirects, and malformed or oversized input where relevant.
- Design mutations for interruption, retries, duplicate delivery, concurrent workers, and partial failure. Use atomic/idempotent behavior where required; do not add coordination without evidence of need.
- Turn work into verifiable goals. Define the check before claiming completion.
- Use test-first development for features and bug fixes where practical; test behavior, boundaries, invalid input, and adversarial cases. Never weaken or delete failing tests without approval.
- Preserve existing user changes. Never fabricate test results, file reads, benchmarks, commits, or deploy status. Never commit, push, deploy, or delete data without authorization.

## Anti-rationalization checks

| Temptation | Required response |
|---|---|
| “A sensible default is faster.” | Label it a proposal; ask if it changes correctness, security, or scope. |
| “The user said not to ask questions.” | Investigate independently, then ask only the material questions. |
| “I can document it as if it were decided.” | Keep it in the open-decision register. |
| “I labeled the invented architecture a proposal, so it is safe.” | A label does not authorize security-, correctness-, or scope-critical design. Provide bounded options and ask first. |
| “The document package is done, so I can start coding.” | Wait for documentation approval and coding authorization. |
| “Tests should pass once this is built.” | State the planned checks, never an unsupported result. |
| “A better adjacent refactor will help.” | Exclude it unless authorized or required for the approved task. |

## Completion criteria

The documentation task is complete only when the selected documents are internally consistent, material uncertainty is resolved or visible, assumptions are labeled, module and test responsibilities are actionable, approval state is explicit, and the coding-agent handoff includes no unsupported claims.
