---
name: redesign-existing-projects
description: Upgrade the design quality of existing websites and apps without rewriting or migrating the stack. Use when auditing or improving an existing UI built with Tailwind, CSS modules, styled-components, vanilla CSS, or similar styling systems; when the user asks for a redesign, premium polish, fewer generic AI patterns, stronger typography and layout, or a more finished product while preserving functionality.
---

# Redesign Existing Projects

## Overview

Audit an existing product, identify generic or unfinished UI patterns, and apply focused upgrades that fit the current stack. Improve what is already there, keep functionality intact, and prioritize changes that create a premium result without a rewrite.

## Workflow

1. Scan the project before changing anything.
   - Identify the framework, routing model, styling system, font loading, icon library, motion approach, and key layout primitives.
   - Check the dependency file before importing anything new.
   - If the project uses Tailwind, confirm whether it is v3 or v4 before touching config or tokens.
   - If the project has no framework-specific styling system, use vanilla CSS.
2. Diagnose before editing.
   - Review the current UI against `references/design-audit.md`.
   - Record concrete problems instead of vague taste judgments.
   - Look for missing states, unfinished flows, and structural layout issues, not just color or spacing problems.
3. Pick the smallest set of upgrades with the biggest effect.
   - Start with typography, palette cleanup, interactive states, layout and spacing, then component swaps.
   - Prefer targeted refactors over introducing a new design system.
   - Keep one clear visual direction instead of layering multiple styles.
4. Implement in place.
   - Preserve existing routes, behavior, data flow, and styling infrastructure.
   - Replace generic patterns with stronger alternatives from `references/upgrade-playbook.md`.
   - Keep changes incremental and easy to review.
5. Verify after each chunk.
   - Run the project's existing checks.
   - Confirm key flows still work.
   - Review desktop and mobile layouts.
   - Check hover, active, focus, loading, empty, and error states where relevant.

## Working Rules

- Work with the existing tech stack. Do not migrate frameworks or styling libraries.
- Do not rewrite from scratch unless the user explicitly asks for it.
- Keep changes reviewable and focused. Prefer a series of small, high-leverage upgrades.
- Remove dead links, fake placeholders, and generic filler copy when encountered.
- Favor semantic HTML and centralized styling over inline patches.
- Use one accent color, one gray family, and a consistent lighting direction.
- Prefer sentence case, realistic content, deliberate asymmetry, and visible state design.
- Use `min-height: 100dvh` instead of `100vh` for full-screen sections.
- Use `transform` and `opacity` for motion, and respect reduced-motion preferences.

## Output Expectations

- If the user asks for an audit, return the concrete issues, the likely impact, and the recommended upgrade order.
- If the user asks for implementation, summarize the diagnosis, make the changes, and report what was verified.
- When assets or copy are missing, use believable placeholders rather than lorem ipsum or obvious fake brands.

## References

- Read `references/design-audit.md` for the full audit checklist.
- Read `references/upgrade-playbook.md` for high-impact upgrade techniques, fix priority, and guardrails.
- Load only the sections relevant to the current project.
