# Asset and Version Management

## Purpose

Track drafts, sources, visual assets, prompts, approvals, final posts, URLs,
and performance reports so every published item has provenance.

## Required Skills

- Assign stable IDs to content cycles, articles, posts, images, prompts, and
  approvals.
- Track artifact versions and revision reasons.
- Preserve relationships between research sources, article claims, social
  variants, image assets, publishing records, and performance reports.
- Avoid overwriting final or approved artifacts without a new version.
- Maintain asset metadata: platform, aspect ratio, alt text, prompt, source,
  status, approval, and final URL.

## Artifact ID Pattern

Use a readable pattern such as:

```text
YYYY-MM-DD-topic-slug
YYYY-MM-DD-topic-slug-blog-v1
YYYY-MM-DD-topic-slug-linkedin-v1
YYYY-MM-DD-topic-slug-hero-image-v1
```

## Asset Register Template

| Asset ID | Type | Platform | Version | Status | Source | Approval | URL/Path |
| --- | --- | --- | --- | --- | --- | --- | --- |

## Guardrails

- Do not delete or overwrite approved artifacts without explicit approval.
- Do not lose the source-to-claim trail.
- Do not publish an asset whose approval status is unknown.
