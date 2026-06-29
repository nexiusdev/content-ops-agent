# Brand Asset Memory

## Purpose

Remember the company logo assets and default logo usage for future generated
images.

## Logo Assets

Optional workspace location:

`agent/assets/brand/company-logo/`

Available files:

| File | Size | Use |
| --- | --- | --- |
| `company-logo-light.png` | TODO | Use on light or white backgrounds. |
| `company-logo-dark.png` | TODO | Use on dark, navy, or high-contrast backgrounds. |

## Default Rule

Future generated blog and social images should follow the configured company
logo policy unless the human owner explicitly asks for a no-logo version.

## Placement Guidance

- Place the logo in a corner safe zone, usually top-right or bottom-right.
- Keep the logo clear of platform UI overlays, captions, and key text.
- Keep enough padding around the logo so it does not feel crowded.
- Use the light-background logo for pale layouts and the dark-background logo
  for dark layouts.
- Prefer compositing the approved PNG logo after image generation when possible
  so the logo stays accurate.
- If the logo is included directly in an image-generation prompt, still perform
  visual QA because generated logos can be distorted.

## Approval Boundary

Adding the logo to draft assets is allowed inside the workspace. External
publishing remains governed by `agent/approvals/human-gates.yaml`.
