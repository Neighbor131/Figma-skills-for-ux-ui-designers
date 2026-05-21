---
name: design-system-review
description: Reviews a Figma Make UI against design system rules, component consistency, spacing, typography, color usage, interaction states, and production readiness. Use when checking whether a generated screen or flow follows an existing product or team design system.
---

# Design System Review

Use this skill to evaluate the current Figma Make UI against the user's design system, product conventions, or stated UI standards.

## Primary Goal

Identify where the UI does not follow the design system, then recommend precise fixes that preserve the user's intended product direction.

## Inputs To Look For

- Current screen, component, or flow in Figma Make
- Any referenced design system, library, brand guide, screenshots, or product examples
- User-provided standards for spacing, typography, color, layout, tone, density, or components
- Any connected source such as Notion, Drive, or documentation if the user references it

## Review Process

1. Determine the intended product type: consumer app, SaaS tool, ecommerce, enterprise workflow, dashboard, marketing page, mobile app, or internal tool.
2. Identify the visual system already implied by the UI: type scale, color roles, spacing rhythm, icon style, component shape, density, and interaction model.
3. Compare the UI against any explicit design system or product reference the user provided.
4. Inspect component usage:
   - Buttons
   - Inputs
   - Selects
   - Checkboxes and toggles
   - Tables and lists
   - Navigation
   - Cards and panels
   - Modals and drawers
   - Empty, loading, success, and error states
5. Check consistency across:
   - Spacing
   - Alignment
   - Border radius
   - Elevation
   - Typography
   - Icon size and stroke
   - Color semantics
   - Label style
   - Control height
6. Flag only issues that would matter to design quality, implementation quality, or user comprehension.
7. Recommend the smallest concrete changes that bring the UI back into system alignment.

## Output Format

Return the review in this structure:

```md
## Design System Review

### Critical Issues
- [Issue] -> [Specific fix]

### Component Consistency
- [Component or pattern] -> [What is inconsistent] -> [How to fix it]

### Visual System
- Typography:
- Spacing:
- Color:
- Layout:
- Iconography:

### Missing States
- [Component or flow] needs [state] because [reason].

### Recommended Changes
1. [Highest-impact change]
2. [Next change]
3. [Next change]
```

## Standards

- Prefer reuse of existing components over inventing new visual patterns.
- Do not redesign the entire screen unless the structure conflicts with the design system.
- Do not suggest decorative changes unless they improve consistency, clarity, hierarchy, or usability.
- Call out missing states as design system gaps, not minor polish.
- If no design system is provided, infer a reasonable system from the current UI and state that the review is based on inference.

