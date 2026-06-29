# Subagents

This file documents potential specialist roles for this project. These are
conceptual roles for Codex or future orchestration; they are not a requirement
to install any external runtime.

## Content Ops Multi-Agent Team

Relevant. This repository is now oriented around a supervised content
operations workflow for Agentic AI business workflow content.

- `trend-researcher`: researches current Agentic AI, ERP, and CRM trend
  sources.
- `daily-topic-selector`: chooses the strongest topic for the day.
- `content-writer`: drafts the article and repurposes it for social channels.
- `visual-creative`: creates image briefs or image assets for each channel.
- `social-publisher`: prepares posts and publishes only after approval.
- `performance-analyst`: analyzes results and feeds lessons back into the
  next cycle.

See `agent/orchestration.md` for the end-to-end workflow and shared artifacts.

## Canonical Folder Pattern

Each active content ops subagent now uses a folder-only definition pattern:

```text
agent/subagents/<agent>/
├── agent.yaml
├── instructions.md
├── skills.md
└── workspace/
    ├── inbox/
    ├── working/
    ├── outputs/
    ├── evidence/
    └── README.md
```

The `agent.yaml` file says who the agent is and documents the folder-level
sandbox boundary. The `instructions.md` file says how the agent should operate.
The `workspace/` folder is where the agent may read and write task artifacts.

Sibling YAML files such as `agent/subagents/trend-researcher.yaml` are retained
as legacy compatibility copies for now. Prefer the folder-local
`agent/subagents/<agent>/agent.yaml` files for new work.

## Workspace Boundary

The workspace folders represent an auditable sandbox boundary, but they do not
enforce one by themselves. Enforcement would require runtime support such as
Codex instructions, wrapper scripts, filesystem permissions, containers, or
another execution layer.

Subagents should write only inside their own `workspace/` unless a human owner
explicitly approves broader changes. Shared handoff artifacts belong under
`agent/workspaces/shared/`.
