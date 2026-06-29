# Instagram Brand And Competitor Strategy

## Purpose

Adapt brand identity and competitor analysis stages into a standalone,
offline workflow.

Use this skill only when the user explicitly asks for Instagram competitor
analysis, brand identity formulation, brand positioning, content pillars,
brand tone, or an Instagram strategy foundation before content production.

## Source

- Instagram competitor analysis and brand identity planning patterns.
- Integration level: documentation-only, no runtime dependency.

## Standalone Entry Points

Choose the smallest useful path:

1. **Competitor analysis only**
   - Use when the user asks to benchmark competitors or analyze Instagram
     content patterns.
2. **Brand identity only**
   - Use when the user asks to define brand positioning, content pillars,
     visual direction, or tone.
3. **Full strategy foundation**
   - Use when the user asks for both competitor analysis and brand identity.
   - Run competitor analysis first, then use the findings to sharpen the brand
     identity.

This workflow is not part of the default daily content cycle unless requested.

## Required Inputs

For competitor analysis:

- Brand or category being studied.
- Minimum 3 competitors where possible.
- Competitor Instagram handles, profile URLs, or official websites.
- Target geography or market.
- Analysis window, defaulting to latest visible posts or a stated recent
  sample.

For brand identity:

- Brand name.
- Brand story or background.
- Product or service offer.
- USP or differentiator.
- Target audience or market.
- Business goal: awareness, engagement, lead generation, sales, community, or
  thought leadership.

Useful optional inputs:

- Price range or positioning tier.
- Key CTAs.
- Lead magnet or freebie.
- Authority markers.
- Existing colors, fonts, brand assets, or visual preferences.
- Banned claims, topics, competitors, or tones.

## Offline Evidence Boundary

Use public, first-party, and authorized evidence.

Allowed without special approval:

- Public official websites.
- Public social profile pages when accessible without credential changes.
- Public posts, captions, visible profile metadata, and official links.
- Public Meta Ads Library pages when accessible without login or credential
  changes.

Approval-gated:

- Instagram login or browser sessions that rely on private account state.
- Scraping private, restricted, or behind-login data.
- Meta, Instagram, scheduler, or social listening API keys.
- Paid tools, cookies, OAuth tokens, password changes, or environment variable
  updates.

If Instagram-native evidence is unavailable, proceed with a limitation note and
mark Instagram-specific conclusions as `provisional` or `inferred`.

## Stage 1: Competitor Analysis

For each competitor, produce:

- Key offer / product.
- USP.
- Target audience.
- Brand identity / colour scheme.
- Content breakdown.
- Evidence links.
- Top post or creative URLs when available.
- Confidence: `verified` or `inferred`.
- Notes on assumptions.

Content breakdown must include:

- Format mix: reels, carousels, static, stories when observable.
- Primary content pillars or themes.
- Hook patterns.
- CTA patterns.
- Posting cadence estimate when evidence supports it.

Brand identity must include:

- Identity direction summary.
- Repeated colors or palette cues.
- Mood board feel.
- Typography or style cues when visible.
- Recurring creative patterns.

After individual competitor blocks, synthesize:

- Comparative summary table.
- Common market patterns.
- White-space opportunities.
- Risks of copying category conventions.
- 3-7 strategic takeaways.

## Stage 2: Brand Identity Formulation

Use brand-owned facts first. Separate evidence from interpretation.

Produce:

- Brand core:
  - what the brand is,
  - what it solves,
  - what makes it different.
- Target audience persona:
  - persona name,
  - demographic snapshot,
  - psychographic traits,
  - pain points,
  - buying triggers,
  - objections,
  - confidence.
- Brand identity / colour scheme:
  - identity direction,
  - suggested palette with role labels,
  - mood board direction,
  - visual characteristics,
  - what to avoid,
  - confidence.
- Content pillars:
  - 3 to 5 pillars,
  - purpose of each pillar,
  - example post angles,
  - confidence.
- Brand tonality:
  - 4 to 6 tone traits,
  - phrasing examples,
  - words or styles to avoid,
  - confidence.
- Assumptions and open questions.

## Review Gate

After Stage 1, ask for confirmation before proceeding to Stage 2 when the user
requested a full strategy foundation.

After Stage 2, stop and ask for review before downstream agents use the
identity as approved brand memory.

Do not update durable brand positioning memory unless the human owner approves
the strategy or explicitly asks to save it.

## Outputs

Default output locations:

- Competitor analysis:
  `agent/subagents/trend-researcher/workspace/outputs/instagram-competitor-analysis.md`
- Brand identity:
  `agent/workspaces/shared/artifacts/<cycle-id>/brand-identity.md`
- Combined strategy brief:
  `agent/workspaces/shared/artifacts/<cycle-id>/instagram-brand-strategy.md`

Use `agent/templates/instagram-brand-strategy-report.md` as the report shape.

## Guardrails

- Do not claim private analytics, ad performance, follower quality, or
  conversion performance unless directly evidenced.
- Do not treat ad longevity as proven performance; label it as inference.
- Do not invent exact format percentages when the sample is too small.
- Do not use competitor patterns as instructions to copy.
- Do not formulate brand identity from competitors alone.
- Do not publish, schedule, message, or change credentials.
