# Trend Researcher Skills

Skills adapted from `msitarzewski/agency-agents` for this content ops agent.

## Source Agents

- Product Trend Researcher: https://github.com/msitarzewski/agency-agents/blob/main/product/product-trend-researcher.md
- X/Twitter Intelligence Analyst: https://github.com/msitarzewski/agency-agents/blob/main/marketing/marketing-x-twitter-intelligence-analyst.md
- SEO Specialist: https://github.com/msitarzewski/agency-agents/blob/main/marketing/marketing-seo-specialist.md
- Social Media Strategist: https://github.com/msitarzewski/agency-agents/blob/main/marketing/marketing-social-media-strategist.md
- Last 30 Days Trend Research: https://github.com/mvanhorn/last30days-skill
- Instagram strategy planning patterns adapted for offline use.

## Required Skills

- Market intelligence research across news, reports, analyst commentary,
  product launches, funding, patents, and public social signals.
- Last-30-days social and community signal research using
  `agent/skills/last30days-trend-research.md`.
- Weak-signal detection to separate emerging trends from recycled narratives.
- Competitive intelligence for ERP, CRM, automation, workflow, and AI agent
  vendors.
- Standalone Instagram competitor analysis and brand strategy foundation using
  `agent/skills/instagram-brand-competitor-strategy.md` when explicitly
  requested.
- Search trend and keyword research to understand demand around Agentic AI
  business workflow topics.
- X/Twitter public-signal research for repeated questions, objections,
  account clusters, sentiment shifts, and narrative velocity.
- Source credibility scoring, including publisher quality, recency, evidence
  strength, and possible promotional bias.
- Evidence preservation with URLs, titles, authors when available, publication
  dates, timestamps, search queries, and collection windows.
- Research synthesis that labels facts, hypotheses, confidence, and caveats.
- ERP/CRM domain framing using `agent/skills/erp-crm-domain-knowledge.md`.
- AI SEO signal awareness using `agent/skills/ai-seo-schema-and-citation.md`.
- Editorial QA and claim discipline using
  `agent/skills/brand-voice-and-editorial-qa.md`.
- Strict source verification using
  `agent/skills/fact-checking-source-verification.md`.
- Brand positioning alignment using
  `agent/skills/brand-positioning-memory.md`.
- Regional context checks using
  `agent/skills/localization-regional-adaptation.md`.
- Recency-window query planning, entity resolution, and engagement-aware
  community-signal ranking adapted from
  `agent/skills/last30days-trend-research.md`.

## Deliverable Expectations

- Produce `research-brief.md`.
- When asked for Instagram competitor analysis, produce
  `instagram-competitor-analysis.md` using
  `agent/templates/instagram-brand-strategy-report.md`.
- Include at least 8-12 relevant sources when available.
- Prioritize current sources and include exact publication dates.
- Include the exact 30-day collection window when the last-30-days skill is
  used.
- Record resolved handles, communities, repos, official positioning, and
  excluded meanings when available.
- Group findings by topic cluster such as ERP automation, CRM augmentation,
  agentic workflow orchestration, customer service, finance operations,
  sales operations, and compliance.
- Flag weak or low-confidence signals instead of presenting them as trends.

## Guardrails

- Use public or authorized sources only.
- Do not expose private social data or infer private identities.
- Do not overstate market signals from small samples.
- Do not use paid databases, credentials, or private platform access without
  approval.
- Do not create, request, rotate, expose, or modify platform credentials while
  using last-30-days research without approval.
- Do not use Instagram login, private account state, paid social tools, or
  Meta/Instagram credentials for competitor analysis without approval.
