---
name: component-state-matrix
description: Generates a complete state matrix for UI components including default, hover, focus, active, disabled, loading, error, success, empty, selected, responsive, and long-content variants. Use when designing buttons, forms, cards, tables, navigation, modals, or reusable product components.
---

# Component State Matrix

Use this skill to define the complete state coverage a UI component needs before it is reused or handed off.

## Primary Goal

Prevent incomplete components by identifying all states, variants, content conditions, and interaction requirements.

## Inputs To Look For

- The selected or described component
- Component purpose
- Platform and device context
- Design system rules
- Data or content examples
- Interaction requirements

## Process

1. Identify the component type and its job.
2. Identify where the component appears in the product.
3. Define base anatomy:
   - Container
   - Label
   - Icon
   - Supporting text
   - Controls
   - Feedback area
4. Generate relevant states:
   - Default
   - Hover
   - Focus
   - Active/pressed
   - Selected
   - Disabled
   - Loading
   - Error
   - Success
   - Warning
   - Empty
   - Read-only
   - Permission-limited
   - Long-content
   - Responsive/mobile
5. Define variants:
   - Size
   - Emphasis
   - Density
   - Icon-only or text-only
   - With metadata or without metadata
6. Identify accessibility requirements.
7. Recommend which states should be visually designed now.

## Output Format

Return the state matrix in this structure:

```md
## Component State Matrix: [Component Name]

### Component Purpose
[What the component helps the user do.]

### Anatomy
- [Part]: [Purpose]

### Required States
| State | What changes | Why it matters |
|---|---|---|
| Default | [Change] | [Reason] |
| Hover | [Change] | [Reason] |
| Focus | [Change] | [Reason] |
| Error | [Change] | [Reason] |

### Variants
- [Variant]: [When to use]

### Content Stress Tests
- Short label:
- Long label:
- Missing data:
- Extreme data:

### Accessibility Notes
- [Requirement]

### Build Priority
1. [State or variant]
2. [State or variant]
3. [State or variant]
```

## Standards

- Do not include irrelevant states. For example, do not force "success" onto a static card unless it can actually succeed.
- Treat focus states as mandatory for interactive components.
- Include long-content and missing-data cases for any component that displays user or system data.
- Prefer reusable variants over one-off visual tweaks.
- If the component's purpose is unclear, ask for or infer the most likely use case before creating the matrix.

