# Reusable Project Knowledge

## Project Architecture

This repository currently appears to be a documentation/control-plane workspace
for an Eve-inspired "agent as a directory" contract.

Known top-level areas:

- `agent/`: AI agent contract, operating instructions, evidence, runs, skills,
  schedules, approvals, and subagent notes.
- `agent/subagents/<agent>/`: canonical subagent definition folders with
  `agent.yaml`, `instructions.md`, `skills.md`, and a task workspace.
- `agent/workspaces/shared/`: shared handoffs, artifacts, and evidence intended
  for more than one agent.
- `agent/knowledge/okf/`: Open Knowledge Format compatible shared memory
  indexes and reusable concepts for agent-readable knowledge.
- `agent/runbooks/`: manual operating guides for supervised content cycles.
- `agent/templates/`: reusable artifact, approval, and asset templates.
- `agent/approvals/records/`: approval records for gated actions.
- `agent/assets/`: asset registers, prompts, image references, and final
  assets.
- `.codex/`: Codex-specific instructions and configuration space.
- `src/`: Reserved for source code if product code is added later.

## Imported Skill Profiles

Relevant skills from `msitarzewski/agency-agents` have been distilled into
per-agent skill profiles:

- `agent/subagents/trend-researcher/skills.md`
- `agent/subagents/daily-topic-selector/skills.md`
- `agent/subagents/content-writer/skills.md`
- `agent/subagents/visual-creative/skills.md`
- `agent/subagents/social-publisher/skills.md`
- `agent/subagents/performance-analyst/skills.md`

These files cite the source GitHub agent definitions and adapt them to this
repository's supervised content operations workflow.

## Additional Shared Skills From High-Star GitHub Repositories

The following shared skills were added after scanning high-star GitHub
repositories for missing capabilities:

- `agent/skills/imported-skill-map.md`
- `agent/skills/brand-voice-and-editorial-qa.md`
- `agent/skills/erp-crm-domain-knowledge.md`
- `agent/skills/ai-seo-schema-and-citation.md`
- `agent/skills/content-calendar-and-campaign-planning.md`
- `agent/skills/workflow-automation-state-management.md`
- `agent/skills/cms-publishing-and-content-modeling.md`
- `agent/skills/platform-integrations-and-security.md`
- `agent/skills/analytics-experimentation-observability.md`
- `agent/skills/platform-image-size-memory.md`
- `agent/skills/brand-asset-memory.md`
- `agent/skills/last30days-trend-research.md`
- `agent/skills/instagram-caption-variants.md`
- `agent/skills/instagram-carousel-reel-creative.md`
- `agent/skills/instagram-offline-scheduling-prep.md`
- `agent/skills/instagram-brand-competitor-strategy.md`

These skills are documentation-level capabilities only. They do not install
runtime dependencies or grant external platform access.

## Native Safety, Governance, and Quality Skills

The following skills are project-native and define the quality/safety layer for
the content operations system:

- `agent/skills/fact-checking-source-verification.md`
- `agent/skills/legal-compliance-policy-review.md`
- `agent/skills/brand-positioning-memory.md`
- `agent/skills/content-originality-review.md`
- `agent/skills/human-approval-workflow.md`
- `agent/skills/crisis-reputation-response.md`
- `agent/skills/community-engagement.md`
- `agent/skills/accessibility-inclusive-content.md`
- `agent/skills/localization-regional-adaptation.md`
- `agent/skills/asset-version-management.md`
- `agent/skills/knowledge-base-learning-curation.md`
- `agent/skills/governance-audit-trail.md`

## Platform Asset Defaults

Image generation and publishing preflight should use
`agent/skills/platform-image-size-memory.md` as the canonical size memory for
blog, Facebook, Instagram, TikTok, X, and LinkedIn assets.

## Brand Asset Defaults

Future generated images should follow the configured brand asset policy in
`agent/skills/brand-asset-memory.md`. Approved logo files, if any, can live
under `agent/assets/brand/company-logo/`.

## Research Signal Defaults

Trend research should use `agent/skills/last30days-trend-research.md` when a
topic needs a current community-signal view from the last 30 days.

## Instagram Offline Production Defaults

Instagram production should use the offline Instagram planning skills:

- `agent/skills/instagram-caption-variants.md` for three caption options.
- `agent/skills/instagram-carousel-reel-creative.md` for carousel, reel, and
  B-roll planning.
- `agent/skills/instagram-offline-scheduling-prep.md` for scheduling package
  preparation that stops before external platform actions.

Use `agent/templates/social-instagram-approval-package.md` when a single
review artifact is useful.

## Instagram Brand Strategy Defaults

When the user explicitly asks for Instagram brand identity or competitor
analysis, use `agent/skills/instagram-brand-competitor-strategy.md` as a
standalone workflow. It can produce competitor analysis only, brand identity
only, or a full strategy foundation. Use
`agent/templates/instagram-brand-strategy-report.md` as the report template.

Do not make this a required step for every daily content cycle unless the user
asks for a strategy refresh.

## OKF Shared Memory Defaults

Use `agent/knowledge/okf/` as the Open Knowledge Format compatible shared
memory layer for the orchestration. OKF files are Markdown with YAML
frontmatter and should point back to source artifacts through the `resource`
field.

Phase 1 is active:

- Root and category indexes live under `agent/knowledge/okf/`.
- Reusable templates live under `agent/templates/okf/`.

Later phases should add OKF frontmatter to key artifacts, let agents consult
OKF memory before new work, and support export/import when needed.

## Coding Conventions

TODO: No source code or framework conventions are currently present.

## Testing Conventions

TODO: No tests or test runner configuration are currently present.

## Deployment Conventions

TODO: No deployment configuration is currently present.

## Known Pitfalls

- Do not install or depend on the real Eve runtime without explicit approval.
- Do not invent project commands when no manifests exist.
- Keep this repository's agent contract separate from any future application
  source code unless the human owner requests integration.
