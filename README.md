# Content Ops Agent for Codex

An open-source, filesystem-first content operations agent template for Codex.
It turns a workspace into an inspectable multi-agent content pipeline with
approval gates, evidence logs, run notes, reusable skills, subagent contracts,
and draft-first publishing workflows.

This repository does not install a runtime or connect to external platforms by
default. It is a documented control plane that Codex and human operators can
use inside any project folder.

## What You Get

- `AGENTS.md` instructions for AI coding agents.
- `agent/instructions.md` operating rules for Codex.
- Human approval gates for publishing, credentials, destructive actions, and
  other risky work.
- Specialist subagents for trend research, topic selection, content writing,
  visual creative, publishing preparation, and performance analysis.
- Reusable skills for brand voice, fact-checking, SEO, platform formats,
  compliance, asset management, governance, and campaign planning.
- Templates for articles, social packs, publishing plans, visual briefs,
  approval records, evidence, and run notes.

## Quick Start

```powershell
git clone https://github.com/nexiusdev/content-ops-agent.git
cd content-ops-agent
```

Open the folder in Codex and start with:

```text
Read AGENTS.md and agent/instructions.md, then help me customize this content
ops agent for my brand and channels.
```

## Install Into An Existing Workspace

Copy `AGENTS.md` and the `agent/` directory into the root of the project where
you want Codex to run the content workflow. Then ask Codex to read `AGENTS.md`
before working.

Recommended first customization pass:

1. Update `agent/agent.yaml` with your owner, purpose, and local path.
2. Replace placeholder brand guidance in `agent/skills/brand-asset-memory.md`
   and `agent/skills/brand-positioning-memory.md`.
3. Confirm which channels, CMS, and analytics tools are approved.
4. Keep `agent/approvals/human-gates.yaml` intact unless your organization has
   a stricter policy.

## Safety Model

The default workflow is offline and approval-gated. Agents may research, draft,
review, and prepare content locally, but they must stop before public
publishing, credentials, destructive operations, production deploys, financial
actions, or customer-impacting changes.

## Repository Status

This is a documentation/control-plane template. There is no package manager,
build command, or test runner yet. Verification is currently done by inspecting
the Markdown/YAML structure and scanning for unsafe local/private data.
