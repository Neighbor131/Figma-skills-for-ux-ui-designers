---
name: prd-to-prototype
description: Converts a PRD, brief, feature request, or product requirements document into a Figma Make prototype plan with screens, states, flows, components, edge cases, and acceptance criteria. Use when building from Notion, Google Drive, pasted requirements, or product specs.
---

# PRD To Prototype

Use this skill to turn product requirements into a clear prototype plan before generating or revising UI.

## Primary Goal

Translate product intent into screens, flows, states, and interface decisions that Figma Make can implement.

## Inputs To Look For

- PRD, product brief, feature request, ticket, or pasted requirements
- User role and target audience
- Success metrics or business goals
- Functional requirements
- Non-functional requirements
- Existing design system, product examples, or brand guidelines
- Connector references such as Notion or Drive

## Process

1. Summarize the product objective in one paragraph.
2. Identify user roles and their jobs-to-be-done.
3. Extract required capabilities and separate them from nice-to-have ideas.
4. Define the core flow:
   - Entry point
   - Main task path
   - Decision points
   - Completion state
   - Recovery paths
5. Define required screens.
6. Define required states for each screen:
   - Empty
   - Loading
   - Default
   - Error
   - Success
   - Permission-limited
   - Long-content
   - Mobile/responsive
7. Identify components and patterns likely needed.
8. Translate requirements into prototype acceptance criteria.
9. If the PRD is vague, make reasonable assumptions and list them clearly.

## Output Format

Return the plan in this structure:

```md
## Prototype Plan

### Product Objective
[Brief summary.]

### Users And Jobs
- [User role]: [job]

### Core Flow
1. [Step]
2. [Step]
3. [Step]

### Required Screens
- [Screen]: [Purpose]

### Required States
- [Screen/component]: default, loading, empty, error, success, [other]

### Components Needed
- [Component] -> [Where used]

### Assumptions
- [Assumption]

### Acceptance Criteria
- [The prototype should...]
```

## Standards

- Do not skip edge cases just because the PRD focuses on the happy path.
- Convert vague requirements into explicit interface decisions.
- Keep the prototype focused on the feature, not a whole app redesign.
- If connectors are available and referenced, use them as source context before making assumptions.
- Make the output immediately usable as a follow-up prompt for Figma Make.

