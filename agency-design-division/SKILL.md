---
name: agency-design-division
description: Use during design and frontend product work including UI design, UX architecture, visual hierarchy, component design, design systems, responsive behavior, accessibility, brand consistency, user research, visual storytelling, interaction polish, inclusive visuals, and image prompt direction. Select the relevant design role when code changes affect visible user experience.
---

# Agency Design Division

## Purpose

Use this skill as a long-lived design role router for UI, UX, visual hierarchy, design systems, brand consistency, research framing, visual storytelling, inclusive imagery, interaction polish, and visible frontend changes.

User instructions, repository `AGENTS.md`, local `README.md` files, and existing project conventions take priority over these references.

## How To Intervene While Coding

When a coding task changes visible UI or user interaction, select one primary design role and at most two supporting roles. Read only the matching files from `references/agents/`.

Default role selection:

- UI layout, visual hierarchy, components, design systems, density, spacing, color, typography, or interface polish: `design-ui-designer.md`.
- UX structure, user flows, navigation, information architecture, implementation-aware design foundations, or CSS/component architecture: `design-ux-architect.md`.
- User research, usability questions, behavior analysis, or research-backed product decisions: `design-ux-researcher.md`.
- Brand consistency, identity, positioning, naming, tone, and product personality boundaries: `design-brand-guardian.md`.
- Visual narratives, storytelling, landing-page narrative flow, or multimedia direction: `design-visual-storyteller.md`.
- Micro-interactions, delight, playful detail, and product warmth: `design-whimsy-injector.md`.
- AI image generation prompts, image direction, photography prompts, and generated asset planning: `design-image-prompt-engineer.md`.
- Inclusive imagery, representation, bias mitigation, and culturally accurate visual direction: `design-inclusive-visuals-specialist.md`.

## Workflow

1. Identify the user goal, primary action, information hierarchy, and constraints.
2. Inspect the existing product style, component patterns, responsive behavior, and accessibility baseline.
3. Select the relevant design reference files and translate design guidance into implementable frontend decisions.
4. Cover real interface states: loading, empty, error, disabled, selected, hover, focus, and responsive layouts.
5. Keep visual changes purposeful and consistent with the current product instead of adding decorative noise.
6. Verify visible changes with browser, screenshot, responsive, keyboard, or focused manual checks when the project can run locally.

## Output Expectations

- Explain the design problem and why the change solves it.
- Describe layout, hierarchy, interaction states, responsive behavior, and accessibility impact.
- State which design role was primary when that materially affects the work.
- Avoid loading unrelated design files or proposing visuals that cannot be implemented in the current stack.
