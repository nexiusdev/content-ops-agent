# Manual Content Cycle Runbook

Use this runbook to execute one supervised content operations cycle without
connecting external platforms or granting credentials.

## Preconditions

- Read `agent/instructions.md`.
- Check `agent/approvals/human-gates.yaml`.
- Choose a cycle ID using `YYYY-MM-DD-topic-slug`.
- Keep all work inside the relevant subagent workspace unless a human owner
  approves broader writes.
- Do not publish externally, send messages, change credentials, activate
  schedulers, or connect APIs during this manual run.

## Cycle Setup

1. Create a folder in `agent/workspaces/shared/artifacts/<cycle-id>/`.
2. Copy artifact templates from `agent/templates/artifacts/` into that folder.
3. Create an asset register from
   `agent/templates/assets/asset-register.md`.
4. Create approval records from
   `agent/templates/approvals/approval-record.yaml` only when a gated action is
   requested.
5. Add handoff notes under `agent/workspaces/shared/handoffs/` when moving work
   between agents.

## Handoff Continuation

After each step's exit gate passes, immediately continue as the next agent in
this runbook. The handoff note should be written as an audit trail and work
packet, then the next agent should take over without waiting for a separate
human prompt.

Pause and ask the human owner in the active chat only when a human approval
gate is reached, required campaign direction is missing, evidence is too weak
to continue responsibly, or the next step would publish, message externally,
connect accounts, activate schedulers, change credentials, delete data, or
affect customers.

## Step 1: Trend Researcher

Workspace: `agent/subagents/trend-researcher/workspace/`

Inputs:

- Date.
- Target keywords.
- Preferred sources, if any.

Actions:

- Research current Agentic AI, ERP, CRM, RevOps, and business workflow signals.
- Save working notes in `workspace/working/`.
- Save final research to `workspace/outputs/research-brief.md`.
- Save source checks to `workspace/evidence/`.
- Copy or link the final brief into the shared cycle folder.

Exit Gate:

- `research-brief.md` includes URLs, source dates, confidence notes, and
  unsupported claims are flagged.

## Step 2: Daily Topic Selector

Workspace: `agent/subagents/daily-topic-selector/workspace/`

Actions:

- Read the research brief.
- Score candidate topics.
- Save final decision to `workspace/outputs/topic-decision.md`.
- Copy or link the final decision into the shared cycle folder.

Exit Gate:

- One topic is selected with thesis, audience, outline, why-now rationale, and
  rejected alternatives.

## Step 3: Content Writer

Workspace: `agent/subagents/content-writer/workspace/`

Actions:

- Draft `article.md`.
- Draft `social-pack.md`.
- Run source, originality, brand, accessibility, localization, and compliance
  checks as documentation notes.
- Save final drafts in `workspace/outputs/`.
- Copy or link final drafts into the shared cycle folder.

Exit Gate:

- Article is approximately 1000 words.
- Social variants are platform-native.
- Claims are supported, softened, or flagged.

## Step 4: Visual Creative

Workspace: `agent/subagents/visual-creative/workspace/`

Actions:

- Create `visual-briefs.md`.
- Include image prompts, aspect ratios, alt text, and asset metadata.
- Save final visual briefs in `workspace/outputs/`.
- Update the asset register.
- Copy or link final visual briefs into the shared cycle folder.

Exit Gate:

- Every planned visual has purpose, platform, dimensions, alt text, and
  provenance.

## Step 5: Social Publisher

Workspace: `agent/subagents/social-publisher/workspace/`

Actions:

- Prepare `publishing-plan.md`.
- Validate artifact versions and approval status.
- Mark publishing as `approval-needed` or `not-approved`.
- Do not post, schedule, or connect platform accounts.
- Save final publishing plan in `workspace/outputs/`.

Exit Gate:

- Publishing plan includes channel, copy source, asset source, approval status,
  and blockers.

## Step 6: Performance Analyst

Workspace: `agent/subagents/performance-analyst/workspace/`

For a dry run, use simulated or placeholder metrics only if clearly labeled.

Actions:

- Create `performance-report.md`.
- Note that real metrics are unavailable unless approved analytics access
  exists.
- Recommend what should be measured after real publishing.
- Capture process improvements for the next cycle.

Exit Gate:

- Report includes metric plan, data-quality notes, experiment ideas, and
  feedback for upstream agents.

## Wrap-Up

- Record evidence under `agent/evidence/`.
- Record run notes under `agent/runs/`.
- Update `agent/learning.md` only for stable, reusable lessons.
- List unresolved approvals, platform choices, and implementation blockers.

## Approval Reminder

The manual cycle may produce publish-ready content, but it must stop before:

- external publishing or messaging;
- credential, token, OAuth, or access changes;
- scheduler activation;
- customer-impacting behavior;
- destructive file or data operations.
