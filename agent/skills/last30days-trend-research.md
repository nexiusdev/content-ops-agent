# Last 30 Days Trend Research

## Purpose

Adapt the `mvanhorn/last30days-skill` pattern for the Trend Researcher agent.
Use it when the research objective is to understand what people have said,
shared, debated, or engaged with around a topic during the last 30 days.

## Source

- Repository: https://github.com/mvanhorn/last30days-skill
- Upstream skill name: `last30days`
- Upstream version inspected: `3.6.0`
- License: MIT
- Intended use in this project: documentation-level capability and optional
  future runtime integration.

## What It Adds

The trend researcher should use this capability to add a recency-weighted,
community-signal lens before selecting daily topics.

Useful signal types:

- Reddit posts and comments.
- X/Twitter public posts and engagement signals, when authorized access exists.
- YouTube videos and transcripts.
- TikTok and Instagram creator signals, when authorized access exists.
- Hacker News developer discussion.
- Polymarket prediction market odds, when relevant.
- GitHub project or person activity.
- Web/news supplementation for context and verification.

## Operating Pattern

When researching a trend topic:

1. Define a 30-day collection window using absolute dates.
2. Resolve the topic before searching:
   - product/company names,
   - founder or public account handles,
   - GitHub repo names,
   - relevant communities or subreddits,
   - official positioning for identifiable companies/products.
3. Create a query plan before running collection:
   - primary query,
   - alternative phrasings,
   - excluded meanings,
   - target sources,
   - ranking question.
4. Collect social/community signals and long-form web/news context.
5. Rank findings by signal quality, not raw mention count alone:
   - engagement,
   - source credibility,
   - community specificity,
   - recency,
   - cross-source corroboration,
   - relevance to ERP, CRM, workflow automation, or Agentic AI.
6. Preserve evidence with URLs, source names, dates, and observed engagement
   where available.
7. Synthesize into the standard `research-brief.md` format for this project.

## Required Research Brief Additions

For any run using this skill, include these fields in `research-brief.md`:

- `Collection window`: exact start and end dates.
- `Signal sources checked`: sources searched or intentionally skipped.
- `Resolved entities`: handles, repos, official sites, communities, and known
  exclusions.
- `Top community signals`: what people are actually reacting to.
- `Top editorial/news signals`: long-form or official context.
- `Trend confidence`: high, medium, or low.
- `Why it matters for ERP/CRM workflows`: concrete operational relevance.
- `Caveats`: missing sources, thin evidence, auth limits, or noisy terms.

## Credential And Approval Boundary

This project does not grant platform credentials by documenting this skill.

Do not create, request, rotate, expose, or modify platform credentials without
the `credential_or_secret_changes` approval gate.

Do not publish externally or message users while researching. External
publishing remains governed by `external_publishing_or_messaging`.

If runtime integration is approved later, prefer a project-scoped install and
write outputs into:

`agent/subagents/trend-researcher/workspace/evidence/`

or the active cycle folder under:

`agent/workspaces/shared/artifacts/<cycle-id>/`

## Project-Specific Focus

For this Content Ops Agent, the trend researcher should prioritize:

- Agentic AI in ERP, CRM, RevOps, finance, service, sales, and operations.
- Business workflow automation with governance, audit, permissions, or human
  approval checkpoints.
- Practical enterprise adoption patterns over hype.
- Signals that can become credible long-form article topics and social content.

## Do Not Use This Skill To

- Treat every high-engagement social post as a trend.
- Replace source verification with social engagement.
- Use private, scraped, credentialed, or paid data without approval.
- Publish raw community comments without context or review.
- Overstate one 30-day window as a long-term market conclusion.
