# Shared Workspace

This shared workspace is for artifacts intentionally exchanged between agents.
It is not a private scratch area for any one subagent.

- `handoffs/`: handoff notes from one agent to another.
- `artifacts/`: shared artifacts that multiple agents need to read.
- `evidence/`: cross-agent evidence, audit notes, and shared verification
  records.

## Rules

- Prefer each subagent's own `workspace/` for private working files.
- Use shared folders only when an artifact is intended for more than one agent.
- Do not delete shared artifacts without human approval.
- Record ownership and source agent in shared handoff files.
- This folder represents a documentation-level boundary. Runtime enforcement
  requires a real execution layer.
