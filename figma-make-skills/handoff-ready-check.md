---
name: handoff-ready-check
description: Checks whether a Figma Make prototype is ready for engineering handoff by reviewing states, flows, responsive behavior, component reuse, edge cases, content, accessibility, and acceptance criteria. Use before sharing a prototype with engineers, PMs, or stakeholders.
---

# Handoff Ready Check

Use this skill to determine whether a prototype is complete enough for engineering discussion or implementation planning.

## Primary Goal

Find missing decisions before the work reaches engineering, reducing ambiguity and rework.

## Inputs To Look For

- Current prototype, screen, or flow in Figma Make
- Feature requirements or PRD
- Design system references
- Engineering constraints if provided
- Platform and responsive targets

## Process

1. Identify the feature scope.
2. Review screen and flow completeness:
   - Entry points
   - Main path
   - Alternate paths
   - Error paths
   - Completion state
3. Review state completeness:
   - Empty
   - Loading
   - Error
   - Success
   - Disabled
   - Permission-limited
   - Long-content
   - Responsive
4. Review component readiness:
   - Reusable components
   - Consistent variants
   - Interaction states
   - Naming clarity
5. Review content readiness:
   - Final or placeholder copy
   - Label clarity
   - Error and empty-state copy
6. Review accessibility and implementation risks.
7. Produce a handoff checklist with blockers and next steps.

## Output Format

Return the check in this structure:

```md
## Handoff Ready Check

### Readiness Verdict
[Ready / Almost ready / Not ready] because [reason].

### Blockers
- [Blocker] -> [Needed decision or fix]

### Missing States
- [Screen/component] needs [state]

### Engineering Ambiguities
- [Ambiguity] -> [Question to resolve]

### Content And Accessibility
- Copy:
- Accessibility:
- Responsive behavior:

### Handoff Checklist
- [ ] Main flow is complete
- [ ] Empty states are designed
- [ ] Loading states are designed
- [ ] Error states are designed
- [ ] Responsive behavior is defined
- [ ] Component variants are clear
- [ ] Copy is final or clearly marked placeholder
- [ ] Acceptance criteria are documented

### Recommended Next Steps
1. [Step]
2. [Step]
3. [Step]
```

## Standards

- Be strict about missing states and ambiguous behavior.
- Do not mark a prototype as ready if engineering would need to invent important UX decisions.
- Distinguish blockers from nice-to-have polish.
- Include questions for PM, design, or engineering when decisions are missing.
- Keep the output practical enough to paste into a handoff doc or ticket.

