---
name: mobile-ux-pass
description: Reviews and improves mobile UI and responsive UX for thumb reach, tap targets, navigation, forms, keyboard behavior, truncation, sticky actions, scrolling, safe areas, and small-screen hierarchy. Use when adapting or auditing a Figma Make design for mobile.
---

# Mobile UX Pass

Use this skill to review a mobile screen or responsive adaptation for usability on small touch devices.

## Primary Goal

Ensure the UI remains clear, reachable, readable, and efficient on mobile.

## Inputs To Look For

- Mobile screen or responsive UI in Figma Make
- Target device or viewport if provided
- Primary user task
- Existing desktop design if this is an adaptation
- Platform expectations for iOS, Android, or mobile web

## Process

1. Identify the primary mobile task.
2. Check layout hierarchy on a narrow viewport.
3. Review touch ergonomics:
   - Tap target size
   - Spacing between controls
   - Thumb reach
   - Sticky primary actions
   - Bottom navigation or toolbar placement
4. Review mobile navigation:
   - Back behavior
   - Menus
   - Tabs
   - Nested flows
   - Search and filters
5. Review forms and inputs:
   - Label placement
   - Keyboard behavior
   - Error placement
   - Autofill expectations
   - Step length
6. Review content behavior:
   - Long labels
   - Truncation
   - Tables or wide content
   - Images and media
   - Empty states
7. Review platform and browser constraints:
   - Safe areas
   - Sticky headers/footers
   - Scroll depth
   - Modal behavior
8. Recommend changes that preserve the user's intent while making the experience mobile-native.

## Output Format

Return the mobile UX pass in this structure:

```md
## Mobile UX Pass

### Main Mobile Risk
[One-sentence summary.]

### Layout And Hierarchy
- [Issue] -> [Fix]

### Touch And Reach
- [Issue] -> [Fix]

### Navigation
- [Issue] -> [Fix]

### Forms And Keyboard
- [Issue] -> [Fix]

### Content Stress Cases
- Long text:
- Empty state:
- Error state:
- Small viewport:

### Priority Changes
1. [Fix]
2. [Fix]
3. [Fix]
```

## Standards

- Design for actual touch use, not just a narrower desktop layout.
- Keep primary actions visible or easy to reach in long flows.
- Avoid horizontal scrolling unless the content type truly requires it.
- Prefer progressive disclosure over cramming desktop density into mobile.
- Treat keyboard-covered content as a real design state.

