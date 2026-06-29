# CMS Publishing and Content Modeling

Inspired by:

- `TryGhost/Ghost`
- `strapi/strapi`
- `payloadcms/payload`
- `directus/directus`
- `gohugoio/hugo`
- `coreyhaines31/marketingskills` content strategy and headless CMS notes.

## Purpose

Prepare the content system to publish blog articles and related assets to a
CMS or static site once the human owner selects a platform and approves access.

## Required Skills

- Define a canonical article content model: title, slug, excerpt, body,
  canonical URL, author, publish date, tags, categories, hero image, alt text,
  sources, and related posts.
- Support draft-first publishing workflows.
- Prepare CMS metadata for SEO and social previews.
- Preserve source links and publication dates.
- Handle image asset references consistently.
- Generate newsletter or membership excerpts when a platform supports them.
- Track CMS platform differences: API-driven headless CMS, static site
  generator, hosted blog, or newsletter-native CMS.

## CMS-Agnostic Article Fields

```yaml
title:
slug:
excerpt:
author:
status: draft
publish_date:
tags:
category:
hero_image:
hero_alt:
canonical_url:
meta_title:
meta_description:
og_title:
og_description:
sources:
```

## Guardrails

- Do not publish to a CMS without approval.
- Do not create or modify CMS credentials without approval.
- Do not assume a CMS choice until the human owner confirms it.
