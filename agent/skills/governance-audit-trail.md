# Governance and Audit Trail

## Purpose

Ensure the content operations system remains inspectable, reversible, and safe
as it moves toward automation.

## Required Skills

- Record who or what triggered each run.
- Record input artifacts, output artifacts, approvals, decisions, and
  unresolved risks.
- Preserve timestamps, owner, platform, status, and next action.
- Maintain a clear trail from research source to claim to article to post to
  performance outcome.
- Identify when human approval gates were checked and what decision was made.
- Support audits after publishing, platform incidents, or performance changes.

## Audit Trail Template

```yaml
run_id:
trigger:
objective:
agents_involved:
input_artifacts:
output_artifacts:
approval_checks:
decisions:
published_urls:
metrics_sources:
risks:
next_action:
```

## Required Records

- Evidence under `agent/evidence/` after meaningful changes.
- Run notes under `agent/runs/` after tasks.
- Approval records for gated actions.
- Asset registers for publishable artifacts.
- Incident records for reputation or policy issues.

## Guardrails

- If it cannot be audited, it should not be automated.
- If approval is ambiguous, treat it as missing.
- Do not rely on memory for publishable or risky decisions.
