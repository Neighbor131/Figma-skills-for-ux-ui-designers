---
name: research-insights-to-ui
description: Converts UX research notes, interview findings, survey themes, usability test observations, or journey insights into concrete UI implications, design principles, prototype changes, and validation questions. Use when translating research into design direction.
---

# Research Insights To UI

Use this skill to turn research findings into practical design decisions for a Figma Make prototype.

## Primary Goal

Bridge the gap between user research and interface changes.

## Inputs To Look For

- Interview notes
- Survey themes
- Usability test findings
- Journey map notes
- Persona or segment notes
- Support tickets or customer feedback
- Current prototype or feature direction

## Process

1. Extract the key user needs, pains, motivations, objections, and behaviors.
2. Group similar findings into themes.
3. Identify what each theme implies for the UI.
4. Translate insights into:
   - Information architecture changes
   - Screen changes
   - Flow changes
   - Component changes
   - Copy changes
   - State changes
   - Trust or reassurance needs
5. Separate evidence-backed recommendations from assumptions.
6. Identify design principles that should guide the prototype.
7. Suggest validation questions for the next test.

## Output Format

Return the translation in this structure:

```md
## Research To UI Translation

### Key Research Themes
- [Theme] -> [Evidence or source note]

### UI Implications
| Research finding | UI implication | Prototype change |
|---|---|---|
| [Finding] | [Implication] | [Change] |

### Design Principles
1. [Principle]
2. [Principle]
3. [Principle]

### Recommended Prototype Changes
1. [Change]
2. [Change]
3. [Change]

### Assumptions To Validate
- [Assumption]

### Next Research Questions
- [Question]
```

## Standards

- Do not treat every research note as equally important.
- Tie each design recommendation back to a user need or observed behavior.
- Avoid generic UX advice unless it follows from the research.
- Clearly label assumptions.
- Recommend changes that can be prototyped, not abstract strategy alone.

