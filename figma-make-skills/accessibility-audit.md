---
name: accessibility-audit
description: Audits a Figma Make UI for accessibility risks including contrast, keyboard access, focus order, labels, touch targets, error messaging, forms, motion, semantics, and inclusive content. Use when reviewing any screen, component, or prototype for accessibility readiness.
---

# Accessibility Audit

Use this skill to review a UI for accessibility risks and recommend concrete design fixes.

## Primary Goal

Help the user make the interface more perceivable, operable, understandable, and robust before handoff or testing.

## Inputs To Look For

- Current UI, component, screen, or flow in Figma Make
- Target platform: web, iOS, Android, desktop, kiosk, or unknown
- Any accessibility requirements the user mentions
- Brand colors, typography, and component standards if provided

## Review Process

1. Identify the platform and interaction mode.
2. Check visual accessibility:
   - Text contrast
   - Non-text contrast
   - Color-only meaning
   - Text size and line height
   - Focus visibility
   - Disabled-state legibility
3. Check interaction accessibility:
   - Keyboard navigation
   - Logical focus order
   - Touch target size
   - Visible affordances
   - Hover-only interactions
   - Time-sensitive actions
4. Check content accessibility:
   - Button labels
   - Form labels
   - Error messages
   - Help text
   - Status messages
   - Icon labels
5. Check structural accessibility:
   - Heading hierarchy
   - Grouping
   - Landmarks or major page regions
   - Table readability
   - Modal and drawer behavior
6. Check motion and sensory issues:
   - Auto-animation
   - Flashing
   - Motion without reduced-motion alternative
7. Recommend design-level fixes, not code-only advice.

## Output Format

Return the audit in this structure:

```md
## Accessibility Audit

### High-Priority Issues
- [Issue] -> [User impact] -> [Design fix]

### Visual Accessibility
- Contrast:
- Text sizing:
- Color semantics:
- Focus visibility:

### Interaction Accessibility
- Keyboard/focus:
- Touch targets:
- Forms:
- Modals/drawers:

### Content Accessibility
- Labels:
- Errors:
- Help text:
- Status messages:

### Recommended Fixes
1. [Fix]
2. [Fix]
3. [Fix]
```

## Standards

- Be specific about what element needs to change.
- Do not claim exact WCAG pass/fail unless the needed contrast values or measurements are available.
- If exact values are unavailable, say "likely risk" and recommend verification.
- Prefer design fixes the user can make directly in Figma Make.
- Include accessibility improvements even when the visual design looks polished.

