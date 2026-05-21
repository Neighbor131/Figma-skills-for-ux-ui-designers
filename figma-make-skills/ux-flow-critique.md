---
name: ux-flow-critique
description: Critiques a product flow for usability, clarity, cognitive load, user intent, missing steps, dead ends, feedback, recovery paths, and decision quality. Use when reviewing UX flows, onboarding, checkout, setup, dashboards, forms, or task-based prototypes.
---

# UX Flow Critique

Use this skill to review a screen sequence, prototype, or product flow from the perspective of user intent and task completion.

## Primary Goal

Find the points where a user might hesitate, misunderstand, abandon the task, make a mistake, or lose confidence.

## Inputs To Look For

- The current prototype, screen, or flow in Figma Make
- The user's stated product goal
- Target audience or user role
- PRD, research notes, journey map, or requirements if referenced
- Any business constraints or conversion goals

## Review Process

1. Identify the user's likely goal in the flow.
2. Identify the business or product goal behind the flow.
3. Map the major steps the UI asks the user to take.
4. Check whether each step answers:
   - What is happening?
   - Why is this needed?
   - What should I do next?
   - What happens after I act?
   - Can I go back or recover?
5. Look for UX risks:
   - Missing context
   - Too many choices
   - Ambiguous labels
   - Hidden system status
   - Unclear primary action
   - Weak confirmation or feedback
   - Missing empty, error, or loading states
   - Dead ends
   - Data loss risks
   - Trust or privacy concerns
6. Separate severe blockers from polish.
7. Recommend changes that improve task completion without bloating the interface.

## Output Format

Return the critique in this structure:

```md
## UX Flow Critique

### Flow Summary
[One paragraph describing what the flow currently asks the user to do.]

### Main UX Risks
- [Risk] -> [Why it matters] -> [Fix]

### Step-by-Step Notes
1. [Step name]: [Issue or strength] -> [Recommendation]

### Missing States Or Paths
- [State/path] is missing. Add it because [reason].

### Copy And Label Improvements
- Current: "[label]"
- Better: "[label]"
- Reason: [why]

### Priority Fixes
1. [Most important fix]
2. [Second fix]
3. [Third fix]
```

## Standards

- Prioritize user comprehension, task progress, and recovery.
- Avoid vague feedback such as "make it simpler"; explain what to remove, merge, rename, or reorder.
- Treat missing states as part of the flow, not as edge-case decoration.
- If the user role is unclear, infer the most likely role and say so.
- Do not propose new product features unless they are required to complete the user journey.

