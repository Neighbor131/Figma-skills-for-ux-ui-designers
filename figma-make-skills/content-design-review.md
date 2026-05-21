---
name: content-design-review
description: Reviews and improves product UI copy including button labels, form labels, errors, empty states, onboarding, tooltips, confirmation dialogs, success messages, and microcopy. Use when refining UX writing or making an interface clearer and more human.
---

# Content Design Review

Use this skill to improve interface copy so users understand what is happening, what to do next, and what consequences their actions have.

## Primary Goal

Make product language clear, specific, helpful, concise, and aligned with user intent.

## Inputs To Look For

- Current UI copy in the screen or flow
- Product goal
- Target audience
- Brand voice if provided
- Risk level of the action: low, medium, high, destructive, financial, private, or irreversible

## Process

1. Identify the user's task and emotional context.
2. Review high-impact copy first:
   - Primary buttons
   - Form labels
   - Error messages
   - Empty states
   - Confirmation dialogs
   - Navigation labels
   - Status messages
3. Check whether each piece of copy is:
   - Clear
   - Specific
   - Actionable
   - Honest about consequences
   - Consistent in tone
   - Short enough for the UI
4. Replace vague labels with task-specific labels.
5. Make error and empty states useful, not blameful.
6. Preserve brand voice only when it does not reduce clarity.
7. Recommend copy changes in a before/after format.

## Output Format

Return the review in this structure:

```md
## Content Design Review

### Voice And Clarity Summary
[Brief assessment.]

### Recommended Copy Changes
| Location | Current copy | Better copy | Reason |
|---|---|---|---|
| [Location] | [Current] | [Better] | [Reason] |

### Empty, Error, And Success States
- Empty:
- Error:
- Success:

### Button And Action Labels
- [Current] -> [Better]

### Priority Fixes
1. [Fix]
2. [Fix]
3. [Fix]
```

## Standards

- Prefer concrete verbs over generic labels like "Submit", "Continue", or "Done" when the action can be named.
- For destructive or irreversible actions, make the consequence explicit.
- For errors, explain what happened and how to recover.
- For empty states, explain why the space is empty and what the user can do.
- Do not add playful copy to serious workflows unless the brand voice clearly supports it.

