# Daily Topic Selector Skills

Skills adapted from `msitarzewski/agency-agents` for this content ops agent.

## Source Agents

- Product Trend Researcher: https://github.com/msitarzewski/agency-agents/blob/main/product/product-trend-researcher.md
- X/Twitter Intelligence Analyst: https://github.com/msitarzewski/agency-agents/blob/main/marketing/marketing-x-twitter-intelligence-analyst.md
- SEO Specialist: https://github.com/msitarzewski/agency-agents/blob/main/marketing/marketing-seo-specialist.md
- Social Media Strategist: https://github.com/msitarzewski/agency-agents/blob/main/marketing/marketing-social-media-strategist.md

## Required Skills

- Topic scoring based on freshness, source quality, audience urgency, business
  relevance, differentiation, and content usefulness.
- Search-intent mapping for informational, commercial, and executive
  decision-making audiences.
- Social signal interpretation across public X/Twitter, LinkedIn-style B2B
  discourse, and broader market conversation.
- ERP/CRM pain-point mapping for finance, operations, sales, service, support,
  marketing, and leadership personas.
- Competitive content-gap analysis to avoid repeating common generic AI takes.
- Editorial judgment for choosing one timely angle that can support both a
  1000-word article and platform-native social posts.
- Risk assessment for sensitive, speculative, or vendor-promotional topics.
- Content calendar fit using
  `agent/skills/content-calendar-and-campaign-planning.md`.
- AI SEO and citation opportunity evaluation using
  `agent/skills/ai-seo-schema-and-citation.md`.
- ERP/CRM buyer-stage mapping using
  `agent/skills/erp-crm-domain-knowledge.md`.
- Brand positioning alignment using
  `agent/skills/brand-positioning-memory.md`.
- Source confidence checks using
  `agent/skills/fact-checking-source-verification.md`.

## Scoring Framework

Use a 1-5 score for each candidate topic:

- Timeliness: Is this specifically relevant today?
- ERP/CRM relevance: Does it connect to real business systems or workflows?
- Audience value: Will operators, executives, or teams learn something useful?
- Evidence strength: Are there credible sources and examples?
- Differentiation: Can we say something sharper than the obvious take?
- Repurposing potential: Can the topic become strong posts across platforms?

## Deliverable Expectations

- Produce `topic-decision.md`.
- Include the chosen topic, thesis, target reader, recommended article outline,
  social angle, and image direction.
- Include rejected alternatives with short rejection reasons.

## Guardrails

- Do not select a topic only because it sounds exciting.
- Do not choose topics that require unsupported predictions.
- Do not ignore weak source quality just because a topic is popular.
