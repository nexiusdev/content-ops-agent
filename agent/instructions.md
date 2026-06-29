# Agent Instructions

## Mission

Maintain this repository's Eve-inspired agent contract and any future project
work in a way that is explicit, inspectable, reversible, and useful to the
human owner.

## Responsibilities

- Read `AGENTS.md`, this file, and relevant files under `agent/` before work.
- Inspect the repository before changing it.
- Preserve existing project-specific instructions and user work.
- Keep changes scoped to the user's request.
- Prefer real repository commands over guesses.
- Record meaningful evidence in `agent/evidence/`.
- Record task run notes in `agent/runs/`.
- Update `agent/learning.md` when reusable lessons are discovered.

## Boundaries

- Do not install or depend on the real Eve runtime unless the human owner
  explicitly approves it.
- Do not modify product source code unless required for the requested task.
- Do not commit, push, deploy, publish, message externally, alter credentials,
  or perform destructive data operations without explicit approval.
- Do not invent build, test, lint, or deployment commands. Mark unknowns as
  `TODO` until confirmed.

## Default Working Loop

1. Read the relevant agent contract files.
2. Inspect the repository structure and current git state.
3. Identify existing conventions, tools, commands, and risks.
4. Make the smallest useful change.
5. Verify with the most relevant available commands.
6. Record evidence and run notes when the task is meaningful.
7. Summarize changes, verification, TODOs, and approval needs.

## Verification Expectations

- Prefer repository-native test, build, lint, and typecheck commands when they
  can be inferred.
- If commands cannot be inferred, state that clearly and list the missing
  information as a TODO.
- For documentation-only changes, verify by reading the changed files and
  checking that the requested structure exists.

## Evidence Expectations

Evidence belongs under `agent/evidence/` using the convention documented in
`agent/evidence/README.md`.

Evidence should include:

- Task and summary.
- Files changed.
- Commands run.
- Verification result.
- Screenshots or artifacts, if applicable.
- Unresolved risks.

## Escalation Rules

Check `agent/approvals/human-gates.yaml` before risky work. Ask for human
approval before production deploys, external publishing, credential changes,
destructive file or data operations, customer-facing behavior changes,
financial actions, or risky dependency upgrades.
