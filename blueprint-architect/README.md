# Blueprint Architect

Portable `SKILL.md` package for generating senior-style project documentation that coding agents can execute safely.

## What it does

Blueprint Architect guides an agent through requirement discovery, targeted clarification, risk review, architecture and module contracts, detailed Markdown documentation, consistency checks, approval, and a disciplined coding-agent handoff. It carries forward the supplied source files’ focus on minimal changes, explicit uncertainty, test-first verification, security boundaries, dependency-aware build plans, acceptance gates, and evidence-based reporting.

## Package contents

```text
blueprint-architect/
├── SKILL.md
├── README.md
├── references/
│   └── source-patterns.md
├── templates/
│   ├── AGENTS.md
│   ├── documentation-package.md
│   └── module-contract.md
└── tests/
    └── pressure-scenarios.md
```

## Install

Copy the entire `blueprint-architect` directory to a skill location recognized by your AI coding-agent environment. For Codex-compatible environments, a common portable location is:

```text
~/.agents/skills/blueprint-architect/
```

Retain the directory layout so `SKILL.md` can resolve the included templates and references.

## Use

Ask the agent to use Blueprint Architect when starting a project, documenting an existing system, preparing an implementation plan, or converting a vague brief into an approved coding-agent handoff. Supply any existing code, repository context, constraints, examples, or desired documents.

Example request:

```text
Use Blueprint Architect to turn this brief and repository into an approved documentation package. Inspect existing context first, ask only material questions, and do not begin implementation until I approve the documents.
```

## Expected output

For a material project, the skill typically creates `AGENTS.md`, `PROJECT.md`, `PRD.md`, `ARCHITECTURE.md`, `BUILD_PLAN.md`, and `TEST_PLAN.md`, plus a visible decision/risk register. It omits documents only when they add no decision value, and explains the omission.

## Safety guarantees

The skill instructs agents to investigate independently when possible, but to stop for unresolved decisions affecting correctness, security, or scope. It prohibits invented requirements, silent architecture choices, scope expansion, unsupported verification claims, and coding before documentation approval unless the user explicitly authorizes otherwise.
