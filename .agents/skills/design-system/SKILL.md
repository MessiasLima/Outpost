---
name: design-system
description: Outpost design system rules for FigCraft. Use whenever you create, edit, or review screens, components, layouts, or styles in Outpost.figcraft — even if the user only says "design this screen", "add a card", "create a component", or asks for UI changes — to enforce shared variables/styles, product-wide consistency, and component hygiene.
---

# Outpost Design System

These rules govern every design change in `Outpost.figcraft` (FigCraft). Outpost is one product: readers move between screens constantly, so every screen and component must feel like it belongs to the same system. Consistency is mandatory.

## Non-negotiables

1. **Consistency across the whole product.** Every screen must reuse the same tokens, patterns, and components as the rest of Outpost. Before inventing something new, check what already exists and reuse it. Visual cohesion is more important than a local one-off tweak.

2. **Never use arbitrary or hardcoded values in screens and components.** Every value must reference the design system:
   - **Colors:** bind fills and strokes to the `Color` collection variables (use the correct Light/Dark mode). Never type a hex value by hand.
   - **Spacing:** bind `gap` and `padding` fields to the `Spacing` collection variables. Never type a raw number.
   - **Shape:** bind `cornerRadius` (and other shape fields where applicable) to the `Radius` collection variables.
   - **Typography:** apply the text styles (`Display/...`, `Headline/...`, `Title/...`, `Body/...`, `Label/...` and their `Emphasized` variants) with `style.apply`. Do not set font family, size, weight, line height, or tracking manually on layers.
   - Bind with `variable.bind {ids, field, variable}` (e.g. `field: "fill"`, `"gap"`, `"padding"`, `"cornerRadius"`) or pass the binding at creation time. After building, run `design.audit` and resolve any `token.hardcoded-color` or `token.hardcoded-number` findings in the scope you touched.

3. **Escalate any missing value to the user before designing around it.** If a screen or component needs a value that is not covered by an existing variable or text style:
   - Stop and tell the user what value is needed, where, and why.
   - Show the nearest existing variables/styles and options: reuse/derive from an existing variable, or add a new variable.
   - Ask the user how to proceed and wait for the answer. Never silently approximate with a raw value, a similar-looking token, or a new variable.

4. **Never create a new variable unless the user explicitly requires it.** Do not add, rename, change, or delete variables, collections, or token values on your own initiative. Even when a missing token is obvious or repeats often, propose it and wait for explicit approval. This includes color, spacing, radius, or any new collection.

5. **Material Design 3 is inspiration, not a cage.** Use MD3 foundations — tonal color roles, type scale, shape scale, elevation/state concepts — as a starting point. Adapt layouts, spacing, and components freely to Outpost's content-hub domain; be creative where it improves clarity, as long as rules 1, 2, and 4 hold. Follow MD3 component behavior where it affects structure — e.g. buttons have no loading/progress state: keep the button `Disabled` and show the `Progress indicator` component with status copy instead.

6. **Propose reusable components, but always confirm first.** When you spot a construct that could be reused on other screens or in other places (buttons, inputs, cards, list rows, status chips, dialogs, navigation items, etc.):
   - Tell the user before building it as a one-off or a component.
   - Propose a component name, its variants/properties, and where it would be reused.
   - Wait for the user's confirmation. Once approved, create a main component and use instances/component properties/variants instead of duplicating layers. Check the `Components` page first so you do not create a duplicate of an existing component.

7. **Keep the `Components` page organized and tidy.** Main components belong on the `Components` page, grouped into clearly named sections by category (e.g. Navigation, Content, Controls, Profile, Detail). Keep consistent order, labels, spacing variables, and clean auto layout; group variants as component sets; no scratch layers, stray duplicates, or screen designs there. Instances belong on screen pages. Tidy the page whenever you add or change components.

8. **Use one screen structure across Desktop and Mobile.** Every platform shares the same UI codebase, so design one layer and component hierarchy per screen and adapt it responsively instead of building separate trees for breakpoints or platforms.
   - Reuse the same components, instances, layer names, and order. Keep the core structure aligned across sizes.
   - Adapt only in normal responsive ways: show/hide layers or component properties, cap widths with `maxWidth` or fixed columns, use fill/hug sizing, wrapping/truncation, safe-area chrome, and spacing/typography tokens. Bind breakpoint thresholds and max-width constraints to the `Breakpoints` variables (`mediumLowerBound` 600, `expandedLowerBound` 840, `largeLowerBound` 1200, `extraLargeLowerBound` 1600) instead of hardcoded pixels.
   - Keep alignment and behavior consistent unless a breakpoint genuinely requires a change. Never create a separate structure just because the platform differs.
   - The 3-panel Outpost layout mirrors the existing design: Home panel 340, list panel 480, detail panel 660, on a 1600-wide frame. Do not clamp these panels to a generic side-panel width.

## Working in FigCraft

- Start by checking the live file before creating anything: `variable.list`, `style.list`, `inspect_document`, existing components/pages. The live file is the source of truth; if it differs from `references/tokens.md`, follow the live file and mention the difference to the user.
- Token snapshot and exact names are in `references/tokens.md`. Read it before styling.
- **`Radius` and `Spacing` contain identical variable names** (`extraSmall`, `small`, `medium`, `large`, ...). Fetch variable IDs from `variable.list` and bind by ID so you never bind the wrong collection's token.
- Use auto layout (`layout`, `gap`, `padding`, `sizingH`/`sizingV`) so spacing tokens stay bound and screens adapt cleanly.
- **Outpost screens** mirror the existing Kotlin Outpost design: Home sections (Articles, Videos, Podcasts, Best repositories, Trending repositories, Discussions, Jobs), Search, Article detail, Video detail, and Profile/settings. Keep the mobile/desktop/3-panel relationships and content hierarchy from the migrated design.
- **Icons use Phosphor (regular).** Import them into FigCraft from the built-in Phosphor icon library (`icons.insert` with `library: "phosphor"`, `variant: "regular"`, 24 px) and bind the imported vector fill to `on-surface-variant`. Icon controls are 40 px visual buttons (enlarge the touch target in Compose, not the layout); when the same icon repeats across screens, propose a reusable `Icon` / `Icon button` component before creating one.
- The `Color` collection uses Light and Dark modes. Bind semantic roles so screens adapt in both modes; verify the result in both Light and Dark.
- Verify visually (`inspect_document` / `screenshot`) and with `design.audit` after each screen or component, then report what you made and any open questions.
- Keep scope tight: do only what the user asked for. Do not add extra collections, styles, pages, or sample boards unless requested.
