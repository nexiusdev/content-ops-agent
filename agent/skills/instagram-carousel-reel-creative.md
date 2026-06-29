# Instagram Carousel And Reel Creative

## Purpose

Adapt Instagram image, carousel, reel, and B-roll planning patterns into this
project's offline visual workflow.

Use this skill when `visual-creative` prepares Instagram visuals, image
prompts, carousel plans, reel concepts, or B-roll prompt packs.

## Source

- Instagram image, carousel, reel, and B-roll planning patterns.
- Integration level: documentation-only, no runtime dependency.

## Default Sizes

Follow `agent/skills/platform-image-size-memory.md`.

- Instagram feed/carousel: `1080x1350 px`, `4:5`.
- Instagram reel/vertical video: `1080x1920 px`, `9:16`.

Future generated images should include the example-company logo by default using
`agent/skills/brand-asset-memory.md`.

## Required Inputs

- Approved Instagram content idea or caption direction.
- Brand identity, tone, and visual direction.
- Target audience and objective.
- Output type: static, carousel, reel, or B-roll prompt pack.
- Any slide text, hook, CTA, or operator notes.

## Static Or Carousel Workflow

1. Resolve the visual brief and identify the exact message each asset must
   support.
2. Choose static image only when one strong visual can carry the idea.
3. Choose carousel when the idea benefits from sequence, education, proof,
   comparison, or story flow.
4. For carousel, plan every slide before generation:
   - slide number,
   - purpose,
   - visual concept,
   - headline or text direction,
   - transition logic.
5. Generate clean visuals with negative space when text overlays are expected.
6. Treat final typography and logo placement as post-production whenever
   practical.
7. Save prompts and asset references using the project asset conventions.

## Reel Workflow

1. Classify the communication job before choosing the reel format:
   educational, founder POV, proof, product/service explanation, or trend-led.
2. Define one core idea only.
3. Build a hook, beat sequence, visual plan, text strategy, and audio direction.
4. Prefer embedded audio in the final export when producing a publish-ready
   reel package.
5. Use native Instagram audio only as a future approval-gated publishing path.
6. Do not mark a reel as publish-ready until asset, caption, audio state, and
   approval status are explicit.

## B-Roll Prompt Pack

When a carousel or reel needs supporting visuals, map text beats to visuals:

```markdown
| Beat | On-screen text or idea | Visual job | Prompt | Notes |
|---|---|---|---|---|
```

Prompts should specify subject, setting, composition, mood, style, aspect
ratio, logo-safe area, and what to avoid.

## Output Requirements

For `visual-briefs.md`, include:

- Instagram asset type.
- Exact size and aspect ratio.
- Slide or beat plan.
- Prompt pack or generated asset paths.
- Logo treatment.
- Alt text.
- Confidence: `verified` or `inferred`.
- Approval status.

## Guardrails

- Do not create fewer than 3 or more than 10 carousel slides unless the user
  explicitly overrides the format.
- Do not mix unrelated visual styles inside one carousel.
- Do not include unsupported claims in image text.
- Do not imply Instagram-native audio was attached unless that publishing step
  actually happened after approval.
- Do not upload or publish assets externally without approval.
