# Instagram Offline Scheduling Prep

## Purpose

Adapt Instagram scheduling preparation patterns into this project's
draft-first, approval-gated publishing workflow.

Use this skill when `social-publisher` prepares Instagram posts for human
review, scheduling, or future publishing without making external platform
changes.

## Source

- Instagram content scheduling preparation patterns.
- Integration level: documentation-only, no runtime dependency.

## Offline Boundary

This skill prepares a publish-ready package only.

Do not:

- call Instagram, Buffer, Hootsuite, Postiz, Blotato, or any scheduler API;
- open browser-native Instagram posting flows;
- create, request, rotate, expose, or modify API keys, OAuth tokens, cookies,
  passwords, or environment variables;
- click final publish, share, schedule, or send buttons.

Those actions require the relevant approval gate in
`agent/approvals/human-gates.yaml`.

## Required Inputs

- Approved or draft Instagram caption.
- Static, carousel, or reel asset references.
- Asset order for carousel.
- Approval status.
- Desired publish date and time when known.
- Audio state for reels:
  - `embedded-in-export`,
  - `voice-led-embedded`,
  - `native-browser-attach-requested`,
  - `recommendation-only`,
  - `not-applicable`.

## Prep Workflow

1. Verify the asset exists and matches the expected Instagram dimensions.
2. Verify carousel order and slide count when applicable.
3. Verify the caption version and CTA.
4. Verify the example-company logo requirement unless a no-logo exception is recorded.
5. Record whether approval is missing, requested, approved, expired, or
   revoked using `agent/skills/human-approval-workflow.md`.
6. For reels, record whether audio is embedded, voice-led, recommended only, or
   waiting for native Instagram attachment.
7. Produce an Instagram row in `publishing-plan.md`.
8. If anything blocks scheduling, return the exact blocker and next manual
   action.

## Publishing Plan Row

Use these fields for Instagram:

```markdown
| Platform | Account | Format | Copy source | Asset source | Asset status | Caption status | Audio state | Scheduled time | Approval status | Publish status | URL | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
```

Allowed publish statuses before approved runtime integration:

- `draft package prepared`
- `waiting for approval`
- `ready for manual scheduling`
- `blocked`

Do not use `scheduled`, `published`, or `live` unless platform confirmation
exists and the required approval record is present.

## Guardrails

- Approval for one Instagram post does not approve another post.
- Approval to draft does not equal approval to schedule or publish.
- If content, caption, asset, slide order, audio, or scheduled time changes,
  check whether prior approval is stale.
- Do not claim native Instagram audio is attached unless the Instagram-native
  flow actually completed after approval.
