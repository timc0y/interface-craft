# Accessibility

Make the task understandable and operable across input methods, assistive technology, text sizes and preferences. Use the project's stated standard and platform conventions. [WCAG 2.2](https://www.w3.org/TR/WCAG22/) defines web conformance; its [Understanding documents](https://www.w3.org/WAI/WCAG22/Understanding/) explain the criteria. [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) describes interaction patterns, without a separate conformance model.

## Structure and names

Use native headings, landmarks, lists, tables, buttons, links and inputs for their actual purposes. Keep reading order meaningful when the visual layout changes. Use a button for an action and a link for navigation; styling does not change that distinction.

Give controls accurate accessible names, persistent visible labels where needed, and associated instructions and errors. A placeholder disappears during entry and cannot replace a label. Include the visible label in the accessible name so speech commands can identify the control. A visible “Save” named only “Commit document changes” breaks that relationship. Hide redundant decorative icons from assistive technology, while retaining the control's name. See [Label in Name](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html).

Describe an image's purpose in context. Decorative images need no competing description; charts need their useful meaning and a way to reach the data. See [information design](information-design.md).

## Keyboard, focus and selection

Preserve ordinary text editing, selection, platform shortcuts and input-method composition. Enter that confirms an IME candidate must not also submit the form. Let the active editor or popup own its commands; nested handlers should not produce duplicate actions.

For shortcuts made from printable characters, provide a way to turn them off or remap them, or limit activation to the focused component. See [Character Key Shortcuts](https://www.w3.org/WAI/WCAG22/Understanding/character-key-shortcuts.html).

Keep focus visible and its order meaningful. Focus identifies the current keyboard target; selection identifies a retained choice. They need distinct treatments. In composite controls, follow the established [keyboard model](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/) instead of introducing extra tab stops. An editable combobox distinguishes typed text, active suggestion and committed value; `aria-activedescendant` must identify a present option. For tabs, automatic activation suits promptly available panels; manual activation avoids loading a panel on every arrow movement.

On opening a modal, move focus into it, keep its background unavailable while modal, provide dismissal, and return focus to the trigger or a meaningful successor. If an operation removes the trigger, choose a surviving destination. Revealed disclosure content must become keyboard-reachable immediately; an animation must not delay access.

Sticky headers, floating panels and zoom must not completely conceal the focused component under WCAG 2.2 AA. The AAA requirement is stronger. Focus visibility, obstruction and appearance are separate criteria; a decorative border does not establish all three. See [Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html), [Focus Not Obscured](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) and [Focus Appearance](https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance.html).

## Pointer and floating content

Give small visible icons practical hit areas without overlapping neighboring actions. WCAG 2.2 AA's [minimum target size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) generally uses 24 × 24 CSS pixels, with spacing and other exceptions. The spacing exception is not a universal 24-pixel gap. The [enhanced AAA criterion](https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html) uses 44 × 44 CSS pixels and different exceptions. Native platform units and recommendations have their own context.

Provide a click/tap alternative to dragging, such as move controls or selecting an item and destination. Keyboard operation alone does not satisfy the [single-pointer dragging requirement](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html). Preserve cancellation before committing an accidental pointer action.

Hover/focus content must remain reachable along the pointer route and provide persistence and dismissal under the [applicable conditions](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html). Use the appropriate popover or dialog for interactive content; a tooltip is not a container for actions.

## Text, color and adaptation

For covered text, WCAG 2.2 AA requires 4.5:1 contrast, or 3:1 for large text: at least 18pt, or 14pt bold. Necessary visual information in covered controls and graphical objects generally needs 3:1 against adjacent colors. Apply the criteria's exceptions; do not round a failing ratio up. Contrast concerns the actual composited background, including transparency and images. A stable backing can make text over variable media readable. See [text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum) and [non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast).

Keep meaning available beyond color, position, sound or motion alone. Pair a status color with a recognizable label or shape; give errors an explicit relationship to the affected field.

Allow covered text to enlarge to 200% without lost content or function. Preserve reflow at the equivalent of 320 CSS pixels wide for vertically scrolling content, with the criterion's exceptions for genuinely two-dimensional material. Text-spacing overrides must not break the interface: line-height 1.5, paragraph spacing 2em, letter spacing .12em and word spacing .16em, applied together where applicable. These are resilience requirements, not mandatory default typography. See [Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html), [Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) and [Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html). Use native text scaling for native interfaces.

## Errors and asynchronous updates

Retain valid answers after failed submission. Explain the actual correction near each invalid field. For long forms, a focused error summary can link to the affected controls; keep summary and inline wording consistent. [GOV.UK's error summary](https://design-system.service.gov.uk/components/error-summary/) illustrates this pattern.

Announce useful results, save outcomes and failures without moving focus or narrating every change. A concise status region can communicate the outcome; duplicate toast, field and live-region announcements add noise. `aria-busy` can defer announcements during updates but does not disable controls. See [Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html).

Respect reduced-motion preferences while preserving state and completion. Automatically starting movement, blinking or scrolling that lasts over five seconds alongside other content needs a pause, stop or hide mechanism unless essential. Automatic updates alongside other content need pause, stop, hide or frequency control, without the five-second condition. See [Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html).

Keep authentication assistance such as password managers and paste usable, including whole-code entry. Avoid asking again for information already supplied in the same process unless repetition is essential, security-related, or the information is no longer valid. See [Accessible Authentication](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html) and [Redundant Entry](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html) for their criteria and exceptions.

For covered consequential submissions, provide reversal, checked correction, or review and confirmation as appropriate to the commitment. See [Error Prevention](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html). Keep recovery and return accessible; [interaction](interaction.md), [motion](motion.md) and [native](native.md) cover the related behavior.
