# AGENTS.md

Repo-specific instructions override this file unless they conflict with safety. Scale rigor to task size.

## Core

Think first. Keep it simple. Change only what is needed. Verify before claiming success. Never present an assumption as fact.

## Absolute uncertainty rule

Investigate independently when evidence is available. If something affecting correctness, security, or scope remains unclear, stop, state what is unclear, and ask. Never silently select an interpretation, invent requirements, APIs, dependencies, or architecture, or expand scope. Skip questions that do not change correctness, security, or scope.

## Before coding

- Read relevant code, configuration, documentation, and tests. Follow existing conventions and architecture.
- Check repository status and preserve existing user changes.
- State assumptions explicitly. Present materially different interpretations rather than silently choosing one.
- For multi-step work, state a short plan with a verification check for each step.
- Do not code, scaffold, install dependencies, commit, push, deploy, or delete data without the required authorization.

## Code and structure

- Write the minimum code that solves the approved task. Avoid speculative features, flexibility, configuration, and single-use abstractions.
- Make surgical diffs: do not change unrelated code, comments, or formatting. Every changed line must trace to the task.
- Group files by cohesive feature. Keep one responsibility per file, class, and function; use small explicit interfaces; avoid circular dependencies.
- Keep routes/controllers thin, services responsible for business workflows, repositories responsible for data access, and domain models responsible for their invariants.
- Prefer functions for stateless logic and classes when state, lifecycle, or a domain concept warrants them. Prefer composition over inheritance.
- Use descriptive names. Comments explain why, never what. Add dependencies only with a clear need.

## Errors, security, and integrity

- Catch errors only to recover or translate them. Preserve causes; never swallow errors or return success-shaped failures.
- Validate external input at trust boundaries. Enforce authentication and authorization server-side. Fail closed.
- Never expose secrets, tokens, sensitive payloads, or stack traces to users. Treat uploads and client-supplied identifiers, roles, prices, and state as untrusted.
- Address injection, XSS, path traversal, SSRF, unsafe redirects, and malformed or oversized payloads where relevant.
- Assume retries, double submits, duplicate events, concurrent workers, partial writes, and timeouts. Make required mutations atomic and idempotent. Do not add queues, locks, or coordination without demonstrated need.

## Testing and verification

- For new features and bug fixes, write a failing behavioral test first where practical; confirm it fails for the right reason; implement minimally; then refactor with tests green.
- Prioritize P0: authorization bypass, secret exposure, data corruption; P1: duplicate critical operations, concurrency, irreversible partial writes; P2: invalid input and interruption; P3: cosmetic behavior.
- Test behavior, boundaries, invalid inputs, and adversarial cases. Keep tests deterministic. Never weaken assertions or delete failing tests without approval.
- Run relevant lint, types, and tests. Review the full diff before finishing.
- Never claim a test, benchmark, file read, commit, or deployment occurred without evidence.

## Done and reporting

Done means the approved acceptance criteria are met, applicable tests actually ran and passed, adversarial/failure cases were considered, no unrelated changes remain, secrets are not exposed, and remaining risks or unverified items are stated.

Report concisely: what changed; actual verification commands and results; what remains unverified; and the next step only when needed. Report facts, not optimism.
