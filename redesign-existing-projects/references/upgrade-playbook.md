# Upgrade playbook

Use this reference after identifying the most visible problems. Choose the smallest set of upgrades that materially improves quality without destabilizing the product.

## Contents

- Preferred sequence
- Typography upgrades
- Layout upgrades
- Motion upgrades
- Surface upgrades
- Guardrails
- Verification

## Preferred sequence

Apply changes in roughly this order unless the product has a more urgent weakness:

1. Swap or improve fonts.
2. Clean up the palette and neutral system.
3. Add hover, active, and focus states.
4. Fix layout, spacing, and container logic.
5. Replace generic component patterns.
6. Add loading, empty, and error states.
7. Polish typography scale, spacing, and rhythm.

This order usually delivers the highest visual return for the least product risk.

## Typography upgrades

- Introduce a stronger display face or a more distinctive sans-serif body stack.
- Use variable font axes when supported for subtle hover or scroll animation.
- Apply outlined-to-fill or masked text treatments sparingly for hero moments.
- Tighten large-display tracking and shorten line-height so headings feel deliberate.
- Give labels and overlines a clear treatment rather than defaulting to all caps everywhere.
- Keep copy blocks narrow enough to read comfortably.

## Layout upgrades

- Break the grid deliberately. Use offset content, controlled overlap, or asymmetric columns.
- Maximize whitespace around the most important element instead of filling every area.
- Use parallax or stacked-card sections only when they support the content and can be implemented safely.
- Try split-screen sections where opposing motion adds useful contrast.
- Replace default equal-card grids with structures that acknowledge content differences.

## Motion upgrades

- Add staggered entry instead of mounting every element at once.
- Prefer spring-like easing over dead-linear motion when the framework supports it.
- Tie reveals to scroll position with masks, wipes, or subtle transforms where appropriate.
- Keep hover and press motion small and crisp. Motion should support weight, not distract from content.
- Respect `prefers-reduced-motion`.

## Surface upgrades

- Build real glass surfaces with blur, an inner border, and a restrained inner shadow rather than blur alone.
- Use spotlight borders or edge highlights to help interactive cards feel alive.
- Add fixed, low-opacity grain or noise overlays when the interface feels too digitally flat.
- Tint shadows to the local palette rather than using neutral black for everything.

## Guardrails

- Keep the existing framework and styling library.
- Do not break existing functionality.
- Check the dependency file before importing a new library.
- If the project uses Tailwind, confirm the version before modifying config or tokens.
- If the project has no framework styling layer, use vanilla CSS.
- Keep changes focused and reviewable. Avoid broad rewrites.
- Prefer believable placeholder content over lorem ipsum, placeholder company names, or fake perfect metrics.

## Verification

- Run the project's existing tests, linting, or build checks.
- Review the changed pages on desktop and mobile breakpoints.
- Confirm key journeys still work end to end.
- Check focus visibility, hover/press states, loading states, empty states, and form validation where the redesign touches those areas.
- Verify that images, icons, and metadata still resolve correctly after the changes.
