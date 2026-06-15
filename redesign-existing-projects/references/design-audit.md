# Design audit

Use this checklist while diagnosing an existing site or app. Record specific issues you can point to in the code or UI. Do not treat every item as mandatory for every product; use judgment based on the product type.

## Contents

- Typography
- Color and surfaces
- Layout
- Interactivity and states
- Content
- Component patterns
- Iconography
- Code quality
- Strategic omissions

## Typography

- Replace browser defaults or blanket Inter usage with a typeface that has more character when the brand allows it. Good defaults: Geist, Outfit, Cabinet Grotesk, Satoshi. For editorial directions, pair a serif display face with a sans-serif body.
- Give headlines presence. Increase display sizes, tighten letter-spacing, and reduce line-height.
- Keep body copy readable. Limit paragraph width to roughly `65ch` and increase line-height.
- Add more hierarchy than just `400` and `700`. Use `500` and `600` where appropriate.
- Use tabular figures or a monospace treatment for data-heavy numbers.
- Adjust tracking intentionally. Use negative tracking on large headings and positive tracking for labels or small caps.
- Stop defaulting to all-caps subheaders. Consider sentence case, lowercase italics, or small caps.
- Fix orphaned last-line words with `text-wrap: balance` or `text-wrap: pretty`.

## Color and surfaces

- Replace pure `#000000` with off-black, charcoal, or a tinted dark.
- Desaturate accents so they sit with neutrals instead of shouting.
- Use one primary accent color unless the product clearly needs more.
- Keep grays in one temperature family. Do not mix warm and cool neutrals casually.
- Remove the default purple-blue AI gradient look unless the brand explicitly calls for it.
- Tint shadows to the page hue instead of using flat black transparency everywhere.
- Add texture where the page feels sterile. Use subtle noise, grain, or micro-patterns.
- Break up overly even gradients with radial layers, mesh behavior, or noise overlays.
- Keep light direction consistent across shadows, highlights, and elevated elements.
- Avoid random dark sections inside otherwise light pages or the reverse. Change tone gradually within one palette family.
- Add depth to empty sections with ambient gradients, soft imagery, masked photos, or subtle patterns. If no assets exist, use believable placeholders such as `https://picsum.photos/seed/{name}/1920/1080`.

## Layout

- Break excessive symmetry. A fully centered, perfectly even layout often looks generic.
- Replace default three-equal-card rows with stronger structures such as zig-zags, asymmetrical grids, masonry, or horizontal scroll.
- Use `min-height: 100dvh` instead of `100vh` for full-screen sections.
- Prefer CSS Grid over brittle flex percentage math for multi-column layout.
- Add a sensible max-width container so wide screens do not stretch content edge to edge.
- Do not force equal card heights when content length varies unless alignment truly requires it.
- Vary radius values. Inner elements usually need tighter radii than outer containers.
- Add overlap or layering where the design feels flat.
- Adjust vertical spacing optically instead of mirroring top and bottom padding by default.
- Question the default left sidebar dashboard layout. Top navigation, floating command surfaces, or collapsible panels can feel cleaner.
- Increase whitespace when the page feels cramped.
- Bottom-align buttons in card groups when cards have different content lengths.
- Start feature lists at the same vertical position across comparable cards such as pricing tables.
- Align shared elements across side-by-side blocks: titles, prices, descriptions, buttons.
- Correct optical alignment issues manually when mathematical centering looks wrong.

## Interactivity and states

- Add hover feedback to buttons and links. Use background shift, subtle scale, or controlled translation.
- Add pressed feedback such as `scale(0.98)` or `translateY(1px)`.
- Give interactive elements transition timing, typically `200ms` to `300ms`.
- Ensure visible focus rings for keyboard navigation.
- Prefer skeleton loaders over generic spinners when content shape is known.
- Design empty states that explain what to do next.
- Add inline error handling to forms and interactive flows. Do not rely on `window.alert()`.
- Remove dead `#` links. Either wire them up or disable them honestly.
- Mark the current page in navigation.
- Use smooth scrolling for anchor navigation where it fits the product.
- Animate with `transform` and `opacity` rather than `top`, `left`, `width`, or `height`.

## Content

- Replace placeholder people names with believable, varied names.
- Replace suspiciously round metrics, prices, dates, and contact details with more organic values.
- Replace obvious fake company names with contextually believable ones.
- Remove AI copy clichés such as "Elevate", "Seamless", "Unleash", "Next-Gen", "Game-changer", "Delve", "Tapestry", and "In the world of".
- Remove unnecessary exclamation marks from confirmations.
- Replace vague error copy such as "Oops!" with direct language.
- Prefer active voice.
- Vary blog and timeline dates when the interface presents a feed or archive.
- Avoid reusing the same avatar for multiple people.
- Never ship lorem ipsum.
- Prefer sentence case over title case on every heading.

## Component patterns

- Question the default white card with border and soft shadow. Use elevation only when it communicates hierarchy.
- Avoid always pairing one filled button with one ghost button. Text links or tertiary actions often read better.
- Replace pill-shaped "New" or "Beta" badges with squares, flags, or plain text when the design permits.
- Do not default to accordion FAQs. Consider searchable help, side-by-side answers, or inline disclosure.
- Replace the standard three-card testimonial carousel with dots. Consider a masonry wall, embedded posts, or a single rotating quote.
- Highlight the recommended pricing tier with emphasis and color, not just extra height.
- Avoid modal overuse. Use inline editing, expandable sections, or slide-overs for simple actions.
- Try rounded squares or squircles instead of only circular avatars.
- Do not assume the light-dark toggle must be a sun and moon switch.
- Simplify footers that turn into four-column link farms.

## Iconography

- Avoid relying only on Lucide or Feather when differentiation matters. Consider Phosphor, Heroicons, or a custom set.
- Replace cliché metaphors such as rocket-for-launch or shield-for-security when better metaphors exist.
- Standardize stroke weights across the icon set.
- Add a favicon.
- Avoid uncanny stock "diverse team" imagery. Prefer real photos, candid shots, or a consistent illustration style.

## Code quality

- Replace div soup with semantic structure such as `nav`, `main`, `section`, `article`, and `aside`.
- Move inline styles into the project's styling system.
- Replace hardcoded pixel widths with relative sizing and max-width constraints where appropriate.
- Add meaningful alt text to images.
- Replace arbitrary `z-index: 9999` values with a deliberate scale.
- Remove commented-out dead code and debug leftovers.
- Verify every import exists in the project dependencies.
- Add or repair meta tags for title, description, and social previews where the stack supports them.

## Strategic omissions

- Add privacy policy and terms links when appropriate.
- Ensure pages have a way back rather than dead-end flows.
- Add a custom 404 page for web apps and sites.
- Add client-side validation for required fields, format checks, and email inputs where relevant.
- Add a skip link for keyboard users.
- Add cookie consent if the project and jurisdiction require it.
