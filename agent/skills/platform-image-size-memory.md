# Platform Image Size Memory

## Purpose

Keep recurring image sizes consistent across content cycles for blog and social
distribution. Visual Creative should use these dimensions when generating or
resizing assets. Social Publisher should use them during preflight checks before
drafting, staging, or publishing.

## Default Sizes

| Channel | Asset Type | Target Size | Aspect Ratio | Notes |
| --- | --- | --- | --- | --- |
| Blog/CMS | Hero image | 1920x1080 px | 16:9 | Use for article hero and Open Graph fallback when no separate OG image exists. |
| Facebook | Feed/link image | 1200x630 px | 1.91:1 | Good default for feed and link-share creative. |
| Instagram | Feed/carousel portrait | 1080x1350 px | 4:5 | Preferred feed/carousel size for vertical presence. |
| Instagram | Story/Reel optional | 1080x1920 px | 9:16 | Use only when the content plan asks for story or reel output. |
| TikTok | Cover/video frame | 1080x1920 px | 9:16 | Leave safe space for platform UI overlays. |
| X | Feed/thread image | 1600x900 px | 16:9 | 1200x675 px is acceptable when a smaller file is required. |
| LinkedIn | Feed image | 1200x627 px | 1.91:1 | Use for article-linked feed graphics and professional post creative. |

## Operating Rules

- Generate at the target aspect ratio whenever possible.
- If image generation returns a near-ratio image, resize with center-cover crop
  to the exact target size before registering the asset.
- Store raw generated masters under `agent/assets/images/raw/<cycle-id>/`.
- Store final platform-ready images under `agent/assets/images/<cycle-id>/`.
- Record final dimensions in the asset register and visual brief.
- Do not publish or upload externally without satisfying
  `external_publishing_or_messaging` approval.

## Current Cycle Example

For cycle `2026-06-18-agentic-ai-erp-crm-workflows`, final generated images are
stored under:

`agent/assets/images/2026-06-18-agentic-ai-erp-crm-workflows/`
