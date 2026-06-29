# Project Agent Contract

This repository uses an Eve-inspired "agent as a directory" contract. The
agent operating model lives in `agent/` so it is explicit, inspectable, and
maintainable by Codex and future human-machine collaboration tooling.

## Required Reading

Any AI coding agent working in this repository must read
`agent/instructions.md` before starting work.

Before risky actions, agents must check
`agent/approvals/human-gates.yaml` and follow the approval requirements there.

## Evidence and Run Notes

After meaningful changes, agents must record evidence under `agent/evidence/`.
Evidence should include what changed, commands run, verification results, and
any unresolved risks.

After completing tasks, agents must record run notes under `agent/runs/`.
Run notes should capture the trigger, objective, actions taken, result, next
action, and blocked status.

When an agent discovers reusable project lessons, stable conventions, or
mistakes that should not be repeated, it must update `agent/learning.md`.

## Human Approval Required

The following actions require human approval before execution:

- Production deploys.
- External publishing or messaging.
- Credential, secret, token, or access changes.
- Destructive file or data operations.
- Financial, trading, payment, or billing actions.
- Customer-impacting behavior changes.
- Dependency upgrades with security or breaking-change risk.
