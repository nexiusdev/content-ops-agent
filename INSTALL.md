# Installation

## Use As A New Workspace

```powershell
git clone https://github.com/nexiusdev/content-ops-agent.git
cd content-ops-agent
```

Open the folder in Codex. Ask Codex to read `AGENTS.md` before changing files.

## Add To An Existing Workspace

Copy these into your project root:

- `AGENTS.md`
- `agent/`

Then customize:

- `agent/agent.yaml`
- `agent/skills/brand-positioning-memory.md`
- `agent/skills/brand-asset-memory.md`
- `agent/orchestration.md`
- `agent/schedules/*.yaml`

## First Codex Prompt

```text
Read AGENTS.md, agent/instructions.md, and agent/approvals/human-gates.yaml.
Then inspect this workspace and adapt the content ops agent template for this
project without publishing anything externally.
```

The template intentionally does not include secrets, generated campaign assets,
run history, platform credentials, or external platform integrations.
