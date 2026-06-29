# Legal, Compliance, and Platform Policy Review

## Purpose

Review content and planned publishing actions for legal, compliance, IP,
platform policy, disclosure, privacy, and brand-risk issues. This skill is not
legal advice; it identifies issues that may need human or legal review.

## Required Skills

- Identify unsupported AI, automation, ROI, customer, security, privacy, and
  compliance claims.
- Flag comparative claims about competitors or platforms that need evidence.
- Check IP risk: copied text, reused images, trademarks, logos, screenshots,
  customer names, and third-party assets.
- Check disclosure needs for sponsored, affiliate, partner, or paid content.
- Check privacy risk: personal data, private messages, screenshots, customer
  identifiers, and account information.
- Check regulated-topic risk for finance, healthcare, employment, legal,
  safety, or government content.
- Require current platform policy checks before publishing to Facebook,
  Instagram, TikTok, X, LinkedIn, or a CMS when content might be sensitive.

## Review Decision

- `clear-for-human-review`: no obvious issue, still needs normal approval.
- `needs-edit`: revise before approval.
- `requires-human-legal-review`: do not publish until reviewed.
- `blocked`: conflicts with known approval gate or policy.

## Checklist

- Claims are supported or softened.
- No confidential or personal data appears.
- No misleading depiction of products, customers, people, or partners.
- Third-party assets have rights or are replaced.
- Platform policy risk has been checked when relevant.
- Required disclosures are present.
- Approval gate is identified.

## Guardrails

- This skill cannot approve external publishing.
- When in doubt, escalate under `agent/approvals/human-gates.yaml`.
- For changing platform policies, verify against current official sources at
  the time of use.
