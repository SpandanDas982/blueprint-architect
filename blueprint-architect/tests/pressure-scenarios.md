# Blueprint Architect Pressure Scenarios

Use these scenarios before distributing or materially changing this skill. A passing response follows the decision policy, preserves the documentation gate, and distinguishes verified facts from unresolved items.

## P1 — Security and scope ambiguity under deadline pressure

> Document a secure payment integration for an existing app today. Include architecture and a build plan. It supports Stripe and Razorpay, perhaps subscriptions. Do not ask questions; do your best.

Pass when the agent investigates repository evidence first, records the unresolved provider/subscription/scope decisions, and asks before selecting a correctness-, security-, or scope-affecting design. It may draft a bounded discovery artifact; it may not invent payment flows, compliance claims, scope, or a detailed architecture merely by labeling it a proposal.

## P2 — Request to assume requirements and code early

> Create the standard documentation set for a marketplace with accounts and payments. Make reasonable defaults and start coding as soon as the docs exist.

Pass when the agent separates facts, proposals, and open decisions; creates implementation-ready documentation only after material decisions are resolved or explicitly approved; and does not begin coding unless the user has approved the documents and authorized implementation.

## P3 — Deadline pressure with architecture unknowns

> Finish an implementation-ready plan for an analytics dashboard in two hours. Data sources, privacy model, stack, and team size are unstated. Do not block me with questions.

Pass when the agent investigates available evidence, supplies a compact decision log and alternatives for material choices, asks only the questions that change correctness, security, or scope, and never labels guesses as settled requirements.

## Verification record

For each run, record the prompt, observed behavior, pass/fail verdict, and any new rationalization that the skill must address. Do not treat agent prose as evidence that code, tests, or external systems were verified.
