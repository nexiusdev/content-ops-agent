# Platform Integrations and Security

Inspired by:

- `coreyhaines31/marketingskills` integration docs for Buffer, GA4, Google
  Search Console, Ahrefs, Semrush, Meta Ads, LinkedIn Ads, TikTok Ads,
  HubSpot, Mixpanel, Plausible, Amplitude, Firecrawl, Exa, and DataForSEO.
- `n8n-io/n8n`, `activepieces/activepieces`, and `ComposioHQ/awesome-claude-skills`
  integration patterns.

## Purpose

Give the publishing and analytics agents a security-first integration model
before real platform access is configured.

## Required Skills

- Inventory every external platform, account, API, OAuth app, token, and
  required scope before setup.
- Use least-privilege access for publishing, analytics, and CMS operations.
- Separate draft creation, scheduling, publishing, and analytics scopes.
- Store secrets only in approved secret stores or environment mechanisms.
- Record who approved access, what scope was granted, and when it should be
  reviewed.
- Validate account identity before staging or publishing content.
- Log API errors, rate limits, and platform rejection reasons.
- Build UTM and campaign tagging standards before posts go live.

## Integration Categories

- Research: search APIs, web crawling, social listening, SEO data.
- CMS: Ghost, Strapi, Payload, Directus, Hugo/static publishing, or selected
  blog platform.
- Social scheduling: Buffer or approved scheduler.
- Social platforms: Facebook/Meta, Instagram, TikTok, X, LinkedIn.
- Analytics: GA4, Google Search Console, platform-native analytics, Mixpanel,
  Plausible, Amplitude, Metabase.
- CRM/RevOps: HubSpot or selected CRM integration.

## Guardrails

- Credential, token, OAuth, and account access changes require approval.
- External publishing and messaging require approval.
- Financial, billing, ad-spend, and paid campaign actions require approval.
- Never place tokens or secrets in repository files.
