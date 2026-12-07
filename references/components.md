# Components and design systems

Reuse meaning and behavior alongside appearance. Start with the existing rendering, state, token, and content owners. A local styling change need not become a system migration.

## Choose the right owner

Find the strongest existing candidate and inspect its actual consumers, including a materially different one. Compare purpose, semantic element, values and events, form participation, loading/error behavior, keyboard interaction, focus, content, themes, and integration boundaries.

Start with the adopted library's components, supported composition, variants and presets before adding custom styling or rebuilding a control. For light brand adaptation, use the theme's colour and type roles while retaining its coherent spacing, geometry and states. Extend only for an observed task or identity need; when choosing a new library, inspect a representative surface before expanding the system.

An action menu and a form select can look alike while serving different tasks. A table containing controls and a keyboard-managed grid also have different contracts. Adding a role does not implement navigation or editing behavior.

| Decision | Use it when |
| --- | --- |
| Reuse | The existing contract fits through its supported API. |
| Add a variant | The same purpose needs a meaningful size, density, or emphasis. |
| Compose | Existing primitives fit; their arrangement belongs to a feature. |
| Keep separate | Purpose, state, domain values, or platform behavior differs materially. |
| Replace a duplicate | One owner can support all affected consumers. |
| Create | A demonstrated need remains unmet. |

Prefer purposeful variants such as compact or destructive over unrelated page flags. Shared input and attachments can support separate new-message and reply compositions without one component accumulating every page mode.

Sources: [APG menu button](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/), [combobox](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/), [grid](https://www.w3.org/WAI/ARIA/apg/patterns/grid/), [Vercel composition patterns](https://github.com/vercel-labs/agent-skills).

## Preserve state when presentation changes

Keep a draft's owner alive when its editor moves between inline, sheet, and dialog presentations. Values, field IDs, form association, focus, caret, and selection are related but distinct concerns. A shared value does not preserve every editor state. React portals preserve context, while changing the target DOM node recreates portal content; CSS inheritance follows the actual DOM location.

For numeric or date fields, retain raw edit text, canonical value, and formatted display separately. Changing units or presentation must not round-trip an untouched value through rounded text. Similar-looking controls may need different domain contracts.

Source: [React portals](https://react.dev/reference/react-dom/createPortal).

## Use optional anatomy deliberately

A component's title, description, badge, and footer are available parts. Include them when the content has a job; a library example is not a requirement to fill every slot. Let absence remove its spacing and chrome; avoid inventing reassurance or adding a new mode solely to hide filler. Use [Design's contribution review](design.md#review-what-each-layer-contributes) for boundaries and [Content](content.md#write-the-actual-state) for badge meaning.

Use the adopted icon family and established meanings for functional controls, consistently across equivalent actions. Retain a visible label when a symbol alone would be unclear, and preserve [accessible names](accessibility.md#structure-and-names). Judge emoji and illustration by their editorial or brand purpose; replacing them with library icons does not justify unnecessary decoration.

Keep visible descriptions separate from accessible-name and description requirements. When omitting optional copy, follow the primitive's supported API and maintain valid IDs and a meaningful name. Keep essential consequences, errors, and recovery discoverable.

Sources: [shadcn Card](https://ui.shadcn.com/docs/components/card), [Radix Dialog](https://www.radix-ui.com/primitives/docs/components/dialog).

## Preserve semantic token roles

Trace foundations and aliases to the editable source: typography, spacing, color, borders, radii, elevation, and motion. Edit a generator's input when outputs are generated. Keep one source of truth and export only for an actual consumer.

Equal values can serve different roles. An action accent, selected row, and decorative tint need not share a semantic token. Conversely, one role may vary by theme or density. Ask whether the decisions should intentionally change together before merging them.

Classify a difference as an intentional variant, a missing supported variant, accidental drift, or a different requirement. Coordinate a density change across control geometry, labels, icons, padding, and popup content. Preserve essential reading sizes. A component's elevation may retain its role while its background changes with the surrounding surface.

Sources: [Design Tokens Community Group format](https://www.designtokens.org/TR/2025.10/format/), [Fluid sizing](https://www.fluidfunctionalism.com/docs/sizes), [Refero's role guidance](https://github.com/referodesign/refero_skill).

## Establish or extend a system

Derive missing decisions from a representative working surface. Define the foundations it needs, their semantic roles, the component states, and the repeated compositions. Keep local variation local until other consumers share the task and behavior. Repetition alone does not justify a broad abstraction.

Document a component's purpose, alternatives, supported states, content behavior, and keyboard/focus contract at its existing owner. Use actual consumers to explain variation. Keep proposed support distinct from behavior already implemented.

Sources: [GOV.UK contribution criteria](https://design-system.service.gov.uk/community/contribution-criteria/), [design.how](https://github.com/arla6ka/design.how).

## Migrate completely

Follow direct imports, wrappers, re-exports, registries, styles, and external consumers where applicable. Map values, events, IDs, routing, form submission, state, and focus before replacing a component. Migrate supported consumers, remove obsolete integration points, and then retire the old implementation. Retain a specific exception where a consumer cannot migrate yet.

For a handoff to another tool or agent, carry role, actual value, editable owner, and representative use. Keep observed values separate from inferred rules and proposed extensions. A screenshot cannot reveal the original token names or alias graph. [AI workflows](ai-workflows.md) covers that transfer.
