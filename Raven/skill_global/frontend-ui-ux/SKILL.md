---
name: frontend-ui-ux
description: Design, implement, redesign or critique a frontend screen, component, navigation flow, responsive layout, visual system or accessible interaction. Use for UI/UX decisions and browser verification. Skip prose-only copyedits, backend-only changes and code fixes without interface design work.
---

# Design around the task

Respect safety, user scope and project constraints first. Apply these design and verification rules within that scope. If a required check is unavailable, keep the result provisional.

## Establish the baseline

1. Identify who is using the interface, the decision or action they need to complete, how often, under which device, language and input constraints, and how success will be observed. Inspect existing routes, components, conventions and behavior.
2. For a visual-only redesign, record and preserve navigation, deep links, data semantics, actions, validation, keyboard behavior, API requests and responses, authentication, permissions and failure handling. Compare representative role-specific flows before and after. Flag incompatible requests separately. Consult `application-security-contracts` only for a substantive contract or access question.
3. **Before editing**, follow the [browser review protocol](references/browser-review.md). Use authorized read-only data when it adds realism and is safe to view. Isolate risky actions, writes and notifications with synthetic fixtures in a safe test environment. Never mutate production. Protect sensitive content in captures and reports.

## Make deliberate choices

- Rank content by task importance. Choose a visual direction that fits the audience, brand and medium. A recurring comparison may need compact aligned rows, persistent filters and visible units. A first visit may need a clear promise, credible evidence and an obvious next action. Let content determine density.
- Use alignment, type scale, whitespace and grouping to make the next step and related information easy to find. Remove repeated containers, filler copy, competing calls to action and ornaments that obscure meaning. Keep imagery, texture, motion or decoration that contributes to identity, comprehension or feedback.
- Reuse project components and semantic tokens for typography, spacing, surfaces, text, actions, states and focus. Give recurring values one source. Check that changing a token works everywhere it is consumed, including other themes.
- Label destinations by purpose, show current location and preserve context on return. Prefer native controls and semantic structure. Use persistent form labels, appropriate input modes, clear requirements and field-specific recovery. Preserve valid entries on error. Provide feedback while work is pending and prevent accidental duplicate submission.
- Match a chart to the comparison. Show units, scale, time range, missing values and series identity. Provide an accessible summary or data table and a keyboard path to details. Avoid relying on hover or hue alone.
- Adapt layout at the widths where content stops working. Preserve reading order and access to secondary actions on small screens. Accommodate long content, supported writing directions, locale formatting, zoom, touch, keyboard, pointer and motion preferences.

## Verify the result

Choose coverage before editing and reassess it after each revision. Always capture and inspect real browser screenshots before and after, test relevant interactions, keyboard access, focus and semantics, fix specific problems and repeat until the evidence supports acceptance.

- **Localized edit** — Check the affected views, states and target viewports. Run fresh color checks on affected uses if the palette, rendered foreground or background, semantic use, focus or status meaning, contrast threshold or theme changes. For unchanged uses only, cite matching prior evidence as reused per the protocol. If evidence is missing or uncertain, run both checks for those uses.
- **Full review** — For a new surface, redesign, broad layout, theme or token change, or a change in workflow risk, exercise the end-to-end task and run fresh checks across all palettes, supported themes, meaningful states, selections and chart series. Escalate to this scope if the impact cannot be bounded.

Fresh color checks require rendered screenshots in normal vision, protanopia, deuteranopia and tritanopia plus separate WCAG AA contrast measurements. Reusing color evidence never replaces current before/after browser inspection.

Report the comparisons, corrections, retests and remaining limitations. If a browser, baseline, simulator, permission or other prerequisite is missing, say exactly which checks remain open. A design proposal, source inspection or passing build cannot stand in for those results.
