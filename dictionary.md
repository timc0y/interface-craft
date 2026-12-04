# UI and UX dictionary

Use these terms to describe a design decision precisely. A concept suggests questions and tradeoffs; it does not prescribe one visual style. Follow a topic's guide for application and its original sources for depth.

## Contents

- [Purpose and cognition](#purpose-and-cognition)
- [Structure and navigation](#structure-and-navigation)
- [Layout and hierarchy](#layout-and-hierarchy)
- [Type and content](#type-and-content)
- [Color and perception](#color-and-perception)
- [Controls and states](#controls-and-states)
- [Forms and feedback](#forms-and-feedback)
- [Access and input](#access-and-input)
- [Motion and continuity](#motion-and-continuity)
- [Systems and collaboration](#systems-and-collaboration)
- [Research and evidence](#research-and-evidence)

## Purpose and cognition

| Concept | Meaning and use |
| --- | --- |
| User interface (UI) | The controls, content and representations through which a person interacts with a system. It includes behavior as well as appearance. |
| User experience (UX) | A person's experience of using or anticipating a product, including understanding, effort, outcomes and context. A polished screen addresses only part of it. |
| User task | An outcome a person is trying to achieve, such as finding a record and correcting it. Describe the complete outcome before optimizing individual controls. |
| Mental model | A person's working explanation of how something behaves. Familiar language and predictable consequences help the interface meet or improve that explanation. |
| Affordance | An action made possible by the relationship between a person and an object. A visible cue communicates an affordance; it is not the action itself. |
| Signifier | A perceivable cue indicating where or how to act, such as a handle or button treatment. It should correspond to a real available action. |
| Mapping | The relationship between a control and its effect. Spatial, linguistic or conventional correspondence can make the result easier to anticipate. |
| Discoverability | How readily someone can find an available capability when needed. A hidden action's technical availability does not make it discoverable. |
| Cognitive load | The mental effort required by a task. Reduce avoidable remembering, interpretation and switching while retaining information necessary to decide. |
| Recognition over recall | Making relevant options and context available so people can recognize them instead of remembering hidden information. This does not require showing every option at once. |

Apply: [design](references/design.md) and [interaction](references/interaction.md). Further reading: [Nielsen's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) and [W3C cognitive accessibility guidance](https://www.w3.org/TR/coga-usable/).

## Structure and navigation

| Concept | Meaning and use |
| --- | --- |
| Information architecture | The organization, naming and relationships of content and destinations. It gives navigation a coherent structure to expose. |
| Taxonomy | A classification scheme for related items. Categories should support the domain and retrieval task rather than simply mirror internal teams. |
| Navigation | The means of moving between destinations or views. Labels should identify where people will arrive and preserve their sense of location. |
| Wayfinding | Understanding current location, available routes and how to return. Page identity, selected navigation and breadcrumbs can contribute. |
| Information scent | Cues that suggest whether a route will lead to relevant information. Specific labels and previews help people choose before opening a destination. |
| Breadcrumb | A representation of a location within a hierarchy. It is usually an ancestry path, not a chronological browser history. |
| Progressive disclosure | Revealing secondary detail when it becomes useful. Keep information that changes the current decision available at that decision. |
| Search | Retrieving items from a query within a defined scope. Make scope, matching behavior and current query understandable. |
| Filtering | Restricting a collection by conditions. Distinguish the filtered result from the complete collection, especially for counts and bulk actions. |
| Sorting | Ordering items by a defined property or sequence. Sorting changes order; it should not silently change membership. |

Apply: [interaction](references/interaction.md) and [information design](references/information-design.md). Further reading: [Cloudscape filtering patterns](https://cloudscape.design/patterns/general/filter-patterns/), [GOV.UK task lists](https://design-system.service.gov.uk/components/task-list/) and [Nielsen's heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/).

## Layout and hierarchy

| Concept | Meaning and use |
| --- | --- |
| Visual hierarchy | Relative emphasis that helps people distinguish primary, supporting and incidental information. It depends on relationships, not just large headings. |
| Composition | The arrangement of content, space and visual elements into a coherent whole. Begin with the task and material rather than a fixed set of section shapes. |
| Alignment | A shared visual reference between elements. Consistent edges or baselines make relationships and comparisons easier to perceive. |
| Grid | A system of tracks and alignment relationships used to organize layout. It can support varied compositions without making every region identical. |
| Proximity | Grouping inferred from relative distance. Make within-group spacing distinct from spacing between unrelated groups. |
| Common region | Grouping created by a shared enclosure or background. Use it where it communicates a useful relationship; unnecessary boxes can compete. |
| Similarity | Grouping inferred from shared appearance. Consistent treatment implies a relationship, so avoid giving unrelated functions an identical signal. |
| Whitespace | Unoccupied space that separates, groups or emphasizes content. Its value comes from these relationships, not from maximizing emptiness. |
| Density | The amount of information and interaction available within an area. Appropriate density depends on task, familiarity and reading conditions. |
| Responsive layout | A layout that adjusts to available space and related constraints. Preserve meaning and usable actions as relationships change. |
| Breakpoint | A threshold at which a layout rule changes. Choose it where the content or interaction needs a different arrangement. |
| Intrinsic sizing | Sizing influenced by the content's own dimensions and available space. It helps layouts accommodate varied labels and data without fixed assumptions. |

Apply: [layout](references/layout.md) and [design](references/design.md). Further reading: [Apple HIG: Layout](https://developer.apple.com/design/human-interface-guidelines/layout), [TypeUI foundations](https://www.typeui.sh/ui-foundations/configurator) and [CSS Grid Layout](https://www.w3.org/TR/css-grid-2/).

## Type and content

| Concept | Meaning and use |
| --- | --- |
| Type hierarchy | Distinct text roles expressed through size, weight, spacing, position and other properties. Use enough distinction to explain structure without inventing a style for every line. |
| Measure | The width of a text column, often discussed as line length. Comfortable reading depends on typeface, size, language and purpose. |
| Leading / line height | The distance allocated between successive lines. It should support the font's metrics, wrapping and reading context. |
| Tracking | Space added or removed across a run of letters. It differs from kerning, which adjusts particular letter pairs. |
| Baseline | The reference line on which most letters sit. Baseline alignment often gives mixed text sizes a clearer relationship than bounding-box alignment. |
| Optical alignment | Adjustment based on perceived visual edges or weight. Geometrically equal positions can look unequal because shapes differ. |
| Microcopy | Short interface text such as labels, hints, errors and confirmations. Its job is to support the actual decision or action. |
| Voice and tone | Voice is a product's recognizable expression; tone adapts that expression to the situation. Clear error recovery need not imitate campaign enthusiasm. |
| Localization | Adapting language and conventions to a locale. It includes formatting, plural rules, direction and text expansion, not merely word substitution. |
| Content model | The structured fields and relationships that own content. Shared facts should remain consistent when rendered in different forms. |

Apply: [typography](references/typography.md) and [content](references/content.md). Further reading: [Apple HIG: Typography](https://developer.apple.com/design/human-interface-guidelines/typography), [Nicole Fenton: Interface Writing](https://www.nicolefenton.com/interface-writing/) and [CSS Fonts](https://www.w3.org/TR/css-fonts-4/).

## Color and perception

| Concept | Meaning and use |
| --- | --- |
| Hue | The color family, such as red, green or blue. Hue alone is insufficient for communicating essential state. |
| Chroma | The intensity of a color relative to a neutral at comparable lightness in a color model. Use it deliberately to distribute emphasis. |
| Lightness | A color model's representation of perceived light or dark appearance. Equal numerical steps do not behave equally in every model. |
| Contrast | A difference that makes elements distinguishable. Text accessibility uses a specified luminance-ratio calculation, not a designer's impression alone. |
| Semantic color | A color assigned to a meaning such as error, selection or success. Preserve that meaning across themes and pair it with another useful cue. |
| Color gamut | The range of colors a space or device can represent. A valid wide-gamut color may need a supported fallback elsewhere. |
| Surface hierarchy | Differences between backgrounds or layers that communicate grouping and depth. Borders, spacing and elevation can contribute alongside color. |
| Dark theme | A coordinated set of darker surfaces and adapted foregrounds. It requires role and contrast decisions rather than simply inverting every color. |

Apply: [typography](references/typography.md), [design](references/design.md) and [accessibility](references/accessibility.md). Further reading: [CSS Color](https://www.w3.org/TR/css-color-4/), [Apple HIG: Color](https://developer.apple.com/design/human-interface-guidelines/color) and [WCAG contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum).

## Controls and states

| Concept | Meaning and use |
| --- | --- |
| Component | A reusable unit of presentation and behavior with a defined contract. Visual resemblance alone does not establish interchangeable behavior. |
| State | A condition that changes an element's meaning, availability or behavior. Model important states explicitly rather than treating them as decorative variants. |
| Hover | A pointer's presence over a target without activation. Essential information and actions need routes for people who cannot hover. |
| Focus | The current destination for keyboard input. Focus is separate from hover and from a retained selection. |
| Selection | A retained choice of item, value or range. Moving focus elsewhere does not necessarily change it. |
| Disabled state | A control that is present but unavailable for activation. Explain consequential unavailability when its cause would otherwise be unclear. |
| Read-only state | A value that can be inspected but not edited. It can remain useful for selection or copying and is not equivalent to disabled. |
| Pending state | An operation has started but its outcome is not confirmed. Keep context and avoid presenting success prematurely. |
| Optimistic update | Showing a likely result before the authoritative operation completes. Define failure, conflict and rollback behavior before relying on it. |
| Modal | A surface that temporarily makes the surrounding interface unavailable. Its interaction and focus behavior must match that promise. |
| Popover | A contextual floating surface near a trigger or anchor. Its semantics depend on its contents and interaction, not merely its placement. |
| Tooltip | Brief supplemental information associated with a control. It should not contain interactive tasks or serve as the sole necessary label. |

Apply: [components](references/components.md) and [interaction](references/interaction.md). Further reading: [ARIA patterns](https://www.w3.org/WAI/ARIA/apg/patterns/) and [Apple HIG: Components](https://developer.apple.com/design/human-interface-guidelines/components).

## Forms and feedback

| Concept | Meaning and use |
| --- | --- |
| Label | The persistent identification of a field or control. It should stay meaningful after an answer is entered. |
| Hint | Supporting instruction for a non-obvious format, constraint or consequence. Avoid using it to repeat the label. |
| Placeholder | Transient example text inside an empty field. It disappears during entry and cannot replace necessary labels or instructions. |
| Validation | Determining whether an answer satisfies known rules. Distinguish an invalid answer from a service failure or an unfinished draft. |
| Error summary | A collected set of submission problems, usually linked to their fields. It helps people find and return to corrections. |
| Feedback | A response that communicates what an action did or what state changed. Match its timing and scope to the real operation. |
| Status message | Information about progress or results that can be announced without moving focus. Avoid announcing every incidental update. |
| Empty state | A meaningful absence of content. First use, filtered-out results and retrieval failure require different explanations. |
| Undo | An action that reverses a completed operation where reversal is supported. It differs from abandoning a draft or requesting cancellation of pending work. |
| Autosave | Persistence initiated without a separate save action. Communicate pending, acknowledged and failed writes accurately; local changes are not yet confirmed storage. |

Apply: [content](references/content.md), [interaction](references/interaction.md) and [accessibility](references/accessibility.md). Further reading: [GOV.UK form structure](https://www.gov.uk/service-manual/design/form-structure), [error summaries](https://design-system.service.gov.uk/components/error-summary/) and [WCAG status messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html).

## Access and input

| Concept | Meaning and use |
| --- | --- |
| Accessibility | Making information and operation available to people with varied abilities and technologies. It concerns the complete task, not a visual style or a single score. |
| Accessible name | The identification exposed to assistive technology for an element. For labeled controls, retain the visible label in that name. |
| Semantic structure | Machine-readable meaning such as heading, list, button or table relationships. Choose elements by purpose before adding custom attributes. |
| ARIA | Attributes that communicate roles, states and properties to accessibility APIs. They do not automatically implement keyboard behavior or repair conflicting markup. |
| Assistive technology | Technology that helps people perceive or operate a system, such as a screen reader or switch input. Different technologies have different interaction needs. |
| Screen reader | Software that presents interface structure and content through speech or braille. Its experience depends on names, roles, order, state and application behavior. |
| Focus order | The sequence reached during keyboard navigation. It must preserve relevant meaning and operation as content changes. |
| Target size | The area that responds to pointer activation. It can be larger than the visible icon; neighboring targets must remain distinguishable and usable. |
| Reflow | Adaptation of content to a constrained viewing area without losing information or function. Meaningfully two-dimensional content has specific considerations. |
| Text resizing | Enlarging text through user or platform settings. The layout must accommodate the resulting content, not merely scale the container. |
| Reduced motion | A preference for less motion, commonly exposed by platform settings. Preserve feedback and state when replacing spatial movement. |
| Input method editor (IME) | A mechanism for composing text, often through intermediate candidates. Keys used to compose or confirm text must not accidentally trigger unrelated actions. |

Apply: [accessibility](references/accessibility.md) and [native](references/native.md). Further reading: [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) and [Apple HIG: Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility).

## Motion and continuity

| Concept | Meaning and use |
| --- | --- |
| Transition | A change between interface states over time. Use it to explain relationships or feedback where it earns its duration. |
| Easing | The progression of an animation's value over time. Choose it from the movement's purpose and interruption behavior. |
| Spring | A motion model based on returning toward a target with simulated physical dynamics. Its parameters affect settling, overshoot and response. |
| Continuity | Preservation of identity, context and relationships through change. It includes retained drafts and focus as well as visible motion. |
| Spatial continuity | A perceptible relationship between an object's old and new positions or forms. It helps explain a change when identities actually correspond. |
| Interruption | A new input or event arriving before an animation or operation finishes. The interface should proceed from the current situation without losing intent. |
| Layout shift | A visible change in geometry when content, fonts or other resources alter the layout. Unplanned shifts can displace reading and interaction targets. |
| Direct manipulation | Acting on represented objects with closely corresponding feedback, such as moving an item. Provide equivalent routes for unsupported input methods. |

Apply: [motion](references/motion.md) and [interaction](references/interaction.md). Further reading: [Apple HIG: Motion](https://developer.apple.com/design/human-interface-guidelines/motion), [Motion documentation](https://motion.dev/docs) and [Alex Reardon's Beautiful interactions](https://medium.com/@alexandereardon/beautiful-interactions-8f67502ccf73).

## Systems and collaboration

| Concept | Meaning and use |
| --- | --- |
| Design system | Shared decisions, components and practices for a product family. Its usefulness depends on clear ownership and real consumer needs. |
| Design token | A named design value or reference, such as a spacing role or semantic color. Preserve role meaning instead of naming only the current appearance. |
| Token alias | A reference from one token to another. A rendered value alone cannot reveal the original alias or its ownership. |
| Variant | An intentional alternative within a component contract. Keep it when it serves a real role; similarity alone is insufficient reason to merge it. |
| Primitive | A foundational element that supplies a focused behavior or semantic contract. Its accessibility still depends on correct composition. |
| Component composition | Building a larger interface from cooperating parts. Shared components must agree about ownership, state, focus and events. |
| Source of truth | The authoritative owner of a fact or behavior. Multiple representations should derive from it instead of quietly diverging. |
| Design handoff | Transferring enough intent, assets, constraints and state behavior for another person or tool to continue. Distinguish observed details from inferred ones. |

Apply: [components](references/components.md) and [AI workflows](references/ai-workflows.md). Further reading: [Design Tokens Community Group](https://www.designtokens.org/), [Storybook documentation](https://storybook.js.org/docs) and [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/).

## Research and evidence

| Concept | Meaning and use |
| --- | --- |
| Heuristic | An informed rule of thumb used to discover possible problems. It prompts judgment rather than proving failure or prescribing one aesthetic. |
| Usability | How effectively and efficiently people can achieve goals, with an acceptable experience in their context. Appearance preference alone does not establish it. |
| Usability study | Observation of people attempting relevant tasks. Its conclusions depend on participants, task conditions and the evidence collected. |
| Preference study | A comparison of what people favor under specified conditions. A preferred artifact may still have unresolved accessibility or task failures. |
| Benchmark | A defined set of tasks, measures and procedures for comparison. Results apply to that setup and version rather than every future product. |
| Prototype | A representation built to explore a design question. Its fidelity and working scope should match that question. |
| Fidelity | How closely a representation matches aspects of an intended experience. Visual fidelity, behavioral fidelity and data realism can differ. |
| Evidence | Information supporting a claim or decision. Separate direct observation, source-reported findings and inference, and retain the link needed to inspect the context. |

Apply: [design](references/design.md) and [AI workflows](references/ai-workflows.md). Further reading: [Contra's Frontier Design Benchmark](https://contralabs.com/research/frontier-design-benchmark), [Design Crit](https://contralabs.com/research/design-crit), [Nielsen's heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) and [source directory](references/sources.md).
