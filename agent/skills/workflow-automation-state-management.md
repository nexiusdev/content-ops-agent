# Workflow Automation and State Management

Inspired by:

- `n8n-io/n8n`
- `activepieces/activepieces`
- `langgenius/dify`
- `browser-use/browser-use`
- `ComposioHQ/awesome-claude-skills`

## Purpose

Define how the multi-agent pipeline should manage state, handoffs, retries,
approval gates, and failure recovery before any production automation exists.

## Required Skills

- Model each content cycle as a state machine with explicit inputs, outputs,
  owners, statuses, and next actions.
- Validate required artifacts before handoff.
- Retry failed steps with specific feedback, not blind repetition.
- Distinguish internal automation from external publishing.
- Maintain idempotency: re-running a step should not duplicate posts, publish
  twice, or overwrite approved artifacts without a record.
- Record approvals, blocked status, and evidence for each cycle.
- Use browser automation only for approved research, QA, or draft preparation
  workflows, not unauthorized account actions.

## Suggested Statuses

- `planned`
- `researching`
- `research-complete`
- `topic-selected`
- `drafting`
- `editorial-review`
- `visuals-ready`
- `publishing-approval-needed`
- `scheduled`
- `published`
- `metrics-pending`
- `reported`
- `blocked`

## Handoff Checks

- Researcher to topic selector: sources include URLs and dates.
- Topic selector to writer: topic has thesis, audience, and outline.
- Writer to visual creative: article and social pack are complete.
- Visual creative to publisher: asset paths, prompts, alt text, and aspect
  ratios are present.
- Publisher to analyst: platform URLs, timestamps, campaign tags, and approval
  records are present.

## Guardrails

- Publishing steps must stop at `publishing-approval-needed` until approval is
  recorded.
- Credential setup, OAuth, API scopes, and token storage require approval.
