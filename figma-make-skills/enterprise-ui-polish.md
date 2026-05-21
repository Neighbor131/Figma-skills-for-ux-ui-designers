---
name: enterprise-ui-polish
description: Improves dense SaaS, dashboard, admin, CRM, analytics, and internal-tool interfaces for clarity, hierarchy, scanning, data density, workflow speed, and professional restraint. Use when a UI should feel like a serious product tool rather than a marketing page.
---

# Enterprise UI Polish

Use this skill to refine operational product interfaces such as dashboards, admin panels, CRM screens, analytics tools, workflow tools, and internal systems.

## Primary Goal

Make the UI clearer, faster to scan, more consistent, and better suited for repeated professional use.

## Inputs To Look For

- Current screen or flow in Figma Make
- Product domain
- Primary user role
- Repeated tasks the user performs
- Data density requirements
- Existing product or design system references

## Process

1. Identify the user's main operational task.
2. Assess whether the screen supports fast scanning:
   - Clear hierarchy
   - Predictable layout
   - Useful grouping
   - Meaningful labels
   - Visible system state
3. Review enterprise patterns:
   - Sidebar navigation
   - Tables
   - Filters
   - Search
   - Bulk actions
   - Detail panels
   - Status badges
   - Pagination
   - Saved views
   - Permissions
   - Audit/history
4. Reduce decorative or marketing-style treatment where it interferes with work.
5. Improve density without making the UI cramped.
6. Identify missing workflow controls and states.
7. Recommend changes that improve professional usability.

## Output Format

Return the polish pass in this structure:

```md
## Enterprise UI Polish

### Current Fit
[Briefly describe whether the UI fits a serious product workflow.]

### Workflow Issues
- [Issue] -> [Impact] -> [Fix]

### Information Architecture
- Navigation:
- Page hierarchy:
- Data grouping:
- Actions:

### Density And Scanning
- [Observation] -> [Recommendation]

### Missing Enterprise Patterns
- [Pattern] -> [Why it is needed]

### Priority Changes
1. [Fix]
2. [Fix]
3. [Fix]
```

## Standards

- Favor utility, hierarchy, and repetition over decorative impact.
- Do not turn product tools into landing pages.
- Use compact components only when readability remains strong.
- Make primary and secondary actions predictable.
- Surface status, ownership, filters, and next actions where they help the user's workflow.

