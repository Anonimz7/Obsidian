# Browser review protocol

## Choose coverage before editing

Always capture and inspect real browser screenshots of the affected views before editing and after each revision. Keep the comparisons below within the chosen scope. Never write to production. Use isolated synthetic fixtures for actions with side effects.

**Localized change with bounded impact** — For a small alignment, spacing or component edit, target the affected viewports, themes, neighboring content, states and interactions. Check keyboard access, focus, semantics and any changed hit areas. Inspect long content where wrapping or clipping is possible. No sweep of unrelated palettes is needed.

- Compare actual rendered colors and adjacent surfaces, including gradients, opacity and overlays. Check semantic use, focus and status meaning, selection cues, theme and applicable contrast threshold. Moving text over a different image region or reducing its weight can invalidate prior results even when tokens match.
- Run both color checks below for affected pairs and rendered states whenever any of those factors or the palette changes. For genuinely unchanged uses, reuse only matching documented evidence for all four modes and contrast. Cite the prior build, artifact, tool and settings, view, theme, state, color pairs, threshold and results. Explain why they still apply and label them reused. If evidence is absent, incomplete or uncertain, run both checks for the affected uses.

**Full review** — For new surfaces, redesigns, broad theme, token or layout changes, changes to workflow risk or uncertain reach, run both checks fresh on every palette, including baseline and candidates, variants, overrides, supported themes, statuses, selections and chart series. Exercise the full workflow. Include both light and dark themes when supported.

- Cover narrow mobile and wide desktop, intermediate widths where the layout changes, and relevant devices such as tablets, kiosks or large displays. Include touch and keyboard, orientation, zoom and reduced motion as applicable. Label emulation accurately.
- Exercise the main task end to end. Include long translated text, long unbroken values, realistic counts, missing data and relevant loading, empty, error, retry, success, disabled, selected, pressed, hover and focus states. Check reflow at 320 CSS px where applicable, text resizing to 200%, overlays, safe areas, virtual keyboards and sticky regions. Keep essential two-dimensional content such as wide tables usable in its own scroll area.

## Set up comparable captures for either scope

List the entry route and action, role, safe data source, expected result, browser/version, viewport, zoom, input method, locale, theme and state. Agree on what must remain usable or visible. Match data, scroll position, motion and font loading across captures so layout changes can be attributed.

Use the first working render for a new surface and identify it as the first iteration. For an audit without edit authority capture the current state and report proposed fixes as unverified. Keep evidence private. Prefer synthetic captures when real data would expose identities or secrets. Never upload private screenshots or palettes to an external simulator without specific authorization.

## Run two independent color checks

1. **Perception.** For each use requiring fresh evidence, capture and inspect screenshots in normal vision and full simulations of protanopia, deuteranopia and tritanopia. One reproducible option is [Chrome DevTools Rendering](https://developer.chrome.com/docs/devtools/rendering/apply-effects/). Select each vision deficiency in turn on the same rendered states, confirm the effect is active, inspect and record the result, then reset. A comparable simulator is fine if it supports all required modes. Confirm saved simulation images actually include the effect before citing them.
2. **Contrast.** With simulation off, measure the actual foreground and adjacent background pairs for each use requiring fresh evidence with a WCAG contrast calculator or equivalent relative-luminance computation. Account for opacity, layered surfaces and the worst background behind text over gradients or images. Use computed colors before font smoothing. Record the pair, state, measured ratio and threshold. Never round up to pass.
   - [WCAG 2.2 SC 1.4.3](https://www.w3.org/TR/WCAG22/#contrast-minimum) requires at least **4.5:1** for normal text including hints, and **3:1** for qualifying large text (at least 18 pt regular or 14 pt bold, or equivalent).
   - [SC 1.4.11](https://www.w3.org/TR/WCAG22/#non-text-contrast) requires **3:1** against adjacent colors for visual details needed to identify applicable controls, states and meaningful graphics. Check custom focus and selection indicators. Document any applicable exception, such as an inactive control. Avoid treating every decorative border as required information.

Across all four views, try to tell meaningful statuses, validation states, links, selections and chart series in scope apart without naming their colors. Check overlapping series, legends and adjacent marks at the rendered size. Pair hue with explicit text, icon shapes, checkmarks, underlines, patterns, markers or line styles. Fix confusing pairs even when numerical contrast passes.

## Interact and record the decision

- Use keyboard alone for the interactions in scope. Check tab order, skip paths, activation, expected arrow keys, escape and focus return, including dialogs. Keep focus visible and clear of overlays. Inspect the accessibility tree for roles, names, values, landmark and heading order, labels, errors and status announcements. Distinguish tree inspection from an actual screen reader test.
- Measure the interactive area. [SC 2.5.8 at AA](https://www.w3.org/TR/WCAG22/#target-size-minimum) calls for at least 24 × 24 CSS px for pointer targets unless an exception applies. Verify the actual rule for spacing (24 CSS px diameter circles), equivalent control, inline text, user agent or essential presentation. Aim for 44 × 44 CSS px or larger where practical for touch comfort. This larger design target is separate from the AA minimum.
- Open and compare the images at useful scale. Identify where attention goes first, which action or value gets lost and where alignment, clipping, density or ambiguous states impede the task. Record the specific symptom and consequence. Correct it within scope, reassess coverage, recapture, rerun required checks and inspect again. Check adjacent views sharing the changed component. If any required evidence is blocked, report the gap and withhold acceptance.
- Keep a compact record per iteration. Include scenario and build, before/after evidence identifiers, issue, change, retest observation, fresh or explicitly reused four-mode results and contrast measurements and interaction outcomes. Cite only evidence actually available. Accept when the task succeeds, protected behavior matches, required checks pass and no material visual problem remains. Record lesser tradeoffs and blocked checks separately. A partial review cannot establish full WCAG compliance.
