# Content Ops Agent Orchestration

This repository defines a supervised multi-agent content operations system.
The workflow focuses on Agentic AI for business workflows, especially ERP and
CRM use cases.

## Operating Principle

Agents may research, analyze, draft, generate creative briefs, and prepare
platform-ready content autonomously. External publishing, messaging, credential
changes, and platform access changes require human approval under
`agent/approvals/human-gates.yaml` unless the human owner later creates a more
specific approved automation policy.

## Handoff Continuation Rule

When an agent completes its exit gate, the next agent in the pipeline should
take over immediately in the same chat. A handoff note is an audit record and
work packet, not a stopping point.

The pipeline should pause and ask the human owner in this chat only when:

- a required approval gate in `agent/approvals/human-gates.yaml` is reached;
- the next action would publish, message externally, connect accounts, activate
  schedulers, change credentials, delete data, or affect customers;
- required campaign input is missing and making an assumption would materially
  change the campaign direction;
- source evidence is too weak to continue without human judgment.

After the human replies, continue from the blocked agent or the next eligible
agent. Record the approval, decision, or blocker in the relevant run notes and
evidence.

## Daily Pipeline

1. Research current articles and signals related to Agentic AI in business
   workflows, ERP, and CRM.
2. Score and select the trending topic for the day.
3. Write a roughly 1000-word article and repurpose it for Facebook, Instagram,
   TikTok, X, and LinkedIn.
4. Generate image briefs or image assets for the blog article and each social
   platform.
5. Prepare or schedule posts for approved channels. Publish only when the
   relevant approval gate has been satisfied.
6. Read platform performance metrics, identify improvements, and publish a
   feedback report for all other agents to use on the next cycle.

## Manual Run Layer

Before connecting external platforms, run the pipeline manually with:

- Runbook: `agent/runbooks/manual-content-cycle.md`
- Artifact templates: `agent/templates/artifacts/`
- Approval records: `agent/approvals/records/`
- Asset registers: `agent/assets/registers/`

Manual runs should copy templates into a cycle folder under
`agent/workspaces/shared/artifacts/<cycle-id>/` and stop before external
publishing, messaging, credential changes, or scheduler activation.

## Agents

| Agent | File | Responsibility |
| --- | --- | --- |
| Trend Research Agent | `agent/subagents/trend-researcher/agent.yaml` | Finds current source articles and market signals. |
| Daily Topic Agent | `agent/subagents/daily-topic-selector/agent.yaml` | Chooses the best topic for the day. |
| Content Writer Agent | `agent/subagents/content-writer/agent.yaml` | Produces the article and social post variants. |
| Visual Creative Agent | `agent/subagents/visual-creative/agent.yaml` | Produces image briefs or generated image assets. |
| Publishing Agent | `agent/subagents/social-publisher/agent.yaml` | Prepares posts and publishes only after approval. |
| Performance Analyst Agent | `agent/subagents/performance-analyst/agent.yaml` | Reviews metrics and creates improvement reports. |

## Workspace Pattern

Each subagent has a definition folder and a workspace folder:

- `agent.yaml`: role, inputs, outputs, skills, handoffs, and documented sandbox.
- `instructions.md`: operating instructions for that agent.
- `skills.md`: local skill profile.
- `workspace/inbox/`: assigned tasks and handoff notes.
- `workspace/working/`: scratch files and drafts.
- `workspace/outputs/`: final deliverables from that agent.
- `workspace/evidence/`: verification notes, logs, and unresolved risks.

Shared cross-agent handoffs and artifacts belong under
`agent/workspaces/shared/`.

The folders represent sandbox boundaries for auditability. They do not enforce
filesystem isolation without a runtime, wrapper, permission, or container layer.

## Shared Artifacts

Use these artifact names when implementing the pipeline:

- `research-brief.md`: sourced trend research with links, dates, and notes.
- `topic-decision.md`: selected topic, scoring rationale, audience angle, and
  rejected alternatives.
- `article.md`: long-form article draft, target length about 1000 words.
- `social-pack.md`: platform-specific posts for Facebook, Instagram, TikTok,
  X, and LinkedIn.
- `visual-briefs.md`: image prompts, aspect ratios, and brand notes for each
  destination.
- `publishing-plan.md`: channel, copy, asset, timing, approval status, and
  publishing result.
- `performance-report.md`: metrics summary, interpretation, recommended
  changes, and experiments for the next cycle.

## Quality Gates

- Research must cite sources and include publication dates.
- Research must pass source verification before claims are reused.
- Topic selection must explain why the chosen topic is timely today.
- Article drafts must avoid unsupported claims and should distinguish facts,
  analysis, and recommendations.
- Article drafts must pass brand voice, editorial QA, and claim support checks
  before publishing preparation.
- Article drafts must pass legal/compliance, originality, accessibility, and
  localization review when relevant.
- Topics and examples should connect to concrete ERP, CRM, RevOps, operations,
  sales, service, or finance workflows.
- Blog-ready drafts should include AI SEO, schema, citation, and CMS metadata
  notes where relevant.
- Social variants must be native to each platform, not identical reposts.
- Visual assets must match platform aspect ratios and should avoid misleading
  depictions of real products or partners.
- Visual assets must be resized to the target dimensions in
  `agent/skills/platform-image-size-memory.md` before staging.
- Visual assets must include alt text and asset/version metadata.
- Publishing must not happen until external publishing approval is satisfied.
- Publishing plans must include approval records, audit trail notes, and asset
  version references.
- Performance reports must feed concrete recommendations back to the research,
  topic, writing, and visual agents.
- Performance reports should normalize platform metrics, state data quality
  caveats, and propose the next experiment.
- Performance learnings should be curated into reusable knowledge when they
  become stable patterns.

## Platform Defaults

- Blog: authoritative article, approximately 1000 words, clear business
  workflow angle.
- Facebook: accessible summary, discussion prompt, optional link.
- Instagram: concise caption, carousel or square/reel visual framing, hashtags.
- TikTok: short video concept, hook, script beats, caption, hashtags.
- X: short post or thread, sharp hook, link where appropriate.
- LinkedIn: executive/business tone, practical lesson, call for discussion.

## Open Implementation Questions

- Which blog/CMS platform should receive the article?
- Which social accounts should the publishing agent access?
- Should posts be published immediately after approval or staged in a scheduler?
- What brand voice, prohibited topics, and visual style guide should be used?
- Which metrics matter most: impressions, clicks, engagement rate, leads,
  conversions, or follower growth?
- Which workflow runtime, if any, should eventually execute the pipeline?
- Which analytics and observability stack should track agent output quality?
- Who is the final human approver for publishing, legal/compliance, brand, and
  crisis response?
