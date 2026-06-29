# Analytics, Experimentation, and Observability

Inspired by:

- `coreyhaines31/marketingskills` analytics, A/B testing, RevOps, ads,
  ad-creative, and social skills.
- `metabase/metabase`
- `langfuse/langfuse`
- `raga-ai-hub/RagaAI-Catalyst`

## Purpose

Help the performance analyst measure content impact, normalize platform
metrics, design experiments, and improve the agents themselves.

## Required Skills

- Create a measurement plan before publishing: business question, primary KPI,
  secondary KPIs, guardrail metrics, data source, and review cadence.
- Normalize metrics across platforms instead of assuming they are equivalent.
- Track social metrics: impressions, reach, views, completion rate, likes,
  comments, shares, saves, clicks, profile visits, follows, and engagement
  rate.
- Track blog metrics: sessions, users, source/medium, search queries, CTR,
  average position, engagement time, scroll depth, conversions, and assisted
  conversions.
- Track RevOps outcomes: subscribers, leads, MQLs, SQLs, opportunities,
  pipeline, win rate, and source attribution when available.
- Design experiments with a hypothesis, variant, primary metric, sample-size
  caveat, duration, and decision rule.
- Maintain agent observability: prompt version, input artifacts, output
  artifacts, review result, revision count, and performance outcome.

## Normalized Metrics

| Metric | Normalized Definition |
| --- | --- |
| Engagement rate | Interactions divided by reach or impressions, with denominator stated |
| Click-through rate | Link clicks divided by impressions or reach, with denominator stated |
| Video completion | Completed views divided by starts or qualified views |
| Conversion rate | Desired action divided by eligible sessions/clicks |
| Content-assisted pipeline | Pipeline associated with tracked content touchpoints |

## Experiment Template

```markdown
# Experiment

Hypothesis:
Variant A:
Variant B:
Primary metric:
Secondary metrics:
Guardrail metrics:
Run window:
Decision rule:
Result:
Learning:
Next action:
```

## Guardrails

- Do not claim causation from weak observational data.
- Do not compare platform metrics without defining denominators.
- Do not access private analytics or CRM data without approval.
- Do not optimize only for vanity metrics when the goal is business workflow
  authority and qualified demand.
