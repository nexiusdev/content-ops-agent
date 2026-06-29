# Human Approval Workflow

## Purpose

Define how content, platform access, publishing, and automation decisions move
through human approval.

## Required Skills

- Identify which approval gate applies to a task.
- Record approver, approval time, scope, artifact version, and exact approved
  action.
- Distinguish approval to draft, approval to schedule, approval to publish, and
  approval to automate future runs.
- Detect whether later edits invalidate prior approval.
- Block execution when approval is missing, stale, ambiguous, or broader than
  the artifact actually reviewed.

## Approval States

- `not-required`: internal-only work with no risky action.
- `needed`: approval required before proceeding.
- `requested`: waiting for human approval.
- `approved`: approval recorded for a specific action and artifact version.
- `rejected`: human rejected the action.
- `expired`: approval no longer valid because content, context, or policy
  changed.
- `revoked`: human withdrew approval.

## Approval Record Template

```yaml
approval_id:
gate:
requested_action:
artifact:
artifact_version:
approver:
approved_at:
expires_at:
conditions:
status:
notes:
```

## Guardrails

- External publishing and messaging require approval.
- Credential, token, OAuth, and platform access changes require approval.
- Customer-impacting, financial, billing, and destructive actions require
  approval.
- Approval for one platform or post does not imply approval for another.
