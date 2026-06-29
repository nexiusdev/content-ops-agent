# Fact Checking and Source Verification

## Purpose

Verify that content claims are true, current, sourced, and accurately
represented before content moves to approval or publishing preparation.

## Required Skills

- Verify source existence, author/publisher, publication date, and URL.
- Check whether each source actually supports the claim attached to it.
- Distinguish primary sources, secondary reporting, opinion, sponsored content,
  vendor marketing, and social posts.
- Confirm quotes, statistics, dates, product names, executive names, policy
  references, and market claims before use.
- Flag stale information that needs live re-checking.
- Track uncertainty explicitly: verified, partially supported, unsupported,
  outdated, or unable to verify.
- Preserve source context so later agents do not detach claims from evidence.

## Claim Register

Use this structure for claims that need verification:

| Claim | Source | Source Date | Verification Status | Notes |
| --- | --- | --- | --- | --- |

## Verification Rules

- Prefer primary sources for product announcements, platform policies,
  financial results, technical documentation, and API capabilities.
- Use current web checks for any claim likely to change over time.
- Do not cite a source for a broader claim than it supports.
- Do not quote long passages. Use short excerpts only when necessary and
  summarize the rest.
- Mark unsourced claims inline or move them to analysis/opinion language.

## Outputs

- `source-verification.md`
- Updated source notes in `research-brief.md`
- Blocking notes for unsupported claims in `article.md` or `social-pack.md`

## Guardrails

- If a claim affects legal, financial, medical, safety, security, or customer
  trust, require current verification before publication.
- If a source cannot be verified, do not publish the claim as fact.
