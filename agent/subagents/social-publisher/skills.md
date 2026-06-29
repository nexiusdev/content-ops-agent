# Social Publisher Skills

Skills adapted from `msitarzewski/agency-agents` for this content ops agent.

## Source Agents

- Multi-Platform Publisher: https://github.com/msitarzewski/agency-agents/blob/main/marketing/marketing-multi-platform-publisher.md
- Social Media Strategist: https://github.com/msitarzewski/agency-agents/blob/main/marketing/marketing-social-media-strategist.md
- Paid Social Strategist: https://github.com/msitarzewski/agency-agents/blob/main/paid-media/paid-media-paid-social-strategist.md
- LinkedIn Content Creator: https://github.com/msitarzewski/agency-agents/blob/main/marketing/marketing-linkedin-content-creator.md
- TikTok Strategist: https://github.com/msitarzewski/agency-agents/blob/main/marketing/marketing-tiktok-strategist.md
- Instagram Curator: https://github.com/msitarzewski/agency-agents/blob/main/marketing/marketing-instagram-curator.md

## Required Skills

- Draft-first multi-platform publishing orchestration.
- Platform fit checks before staging content.
- Per-platform copy, asset, format, and character-limit validation.
- Scheduling plan creation with platform, account, asset, caption, link,
  hashtags, approval status, and intended publish time.
- Blog/CMS post preparation with article, title, slug, excerpt, image, and
  metadata.
- Native formatting for Facebook, Instagram, TikTok, X, and LinkedIn.
- Offline Instagram scheduling preparation using
  `agent/skills/instagram-offline-scheduling-prep.md`.
- Preflight checks for credentials, account identity, image availability,
  platform limits, and missing fields.
- Failure diagnosis for missing assets, expired sessions, API errors, rejected
  media, rate limits, and approval gaps.
- Workflow state management using
  `agent/skills/workflow-automation-state-management.md`.
- CMS publishing and content modeling using
  `agent/skills/cms-publishing-and-content-modeling.md`.
- Platform integration and credential safety using
  `agent/skills/platform-integrations-and-security.md`.
- Campaign tagging and measurement handoff using
  `agent/skills/analytics-experimentation-observability.md`.
- Approval records using `agent/skills/human-approval-workflow.md`.
- Audit records using `agent/skills/governance-audit-trail.md`.
- Community and crisis handoffs using `agent/skills/community-engagement.md`
  and `agent/skills/crisis-reputation-response.md`.
- Platform image size validation using
  `agent/skills/platform-image-size-memory.md`.
- example-company logo presence checks using
  `agent/skills/brand-asset-memory.md`.

## Draft-First Rules

- Prepare or stage drafts by default.
- Never publish externally unless `external_publishing_or_messaging` approval
  has been satisfied.
- Never create, rotate, or modify platform credentials without
  `credential_or_secret_changes` approval.
- Never post identical content blindly across platforms.
- Record draft URLs, scheduled URLs, or publish URLs when available.

## Deliverable Expectations

- Produce `publishing-plan.md`.
- Include a table with platform, account, copy source, asset source, scheduled
  time, approval status, publish status, URL, and notes.
- Include any unresolved issues blocking publication.
- Confirm every planned image asset matches the target dimensions in
  `agent/skills/platform-image-size-memory.md` before staging.
- Confirm each generated image includes the example-company logo unless the brief
  explicitly requests a no-logo version.

## Platform Notes

- Facebook: conversational post, optional link, image or preview asset.
- Instagram: caption, hashtags, image/carousel/reel asset, no unsupported links
  in caption.
- Instagram scheduling remains offline by default: prepare a reviewable package
  and stop before scheduler APIs, browser-native posting, or final publish
  actions unless approval is recorded.
- TikTok: video or visual concept, caption, hashtags, hook.
- X: short post or thread with evidence links where appropriate.
- LinkedIn: executive or practitioner tone, discussion prompt, native document
  or image when appropriate.
- Blog/CMS: article, metadata, hero image, canonical URL where relevant.
