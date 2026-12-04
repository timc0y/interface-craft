# Interaction

Design the path from intent to an understood outcome. A polished control still needs a clear owner for its value, operation, and feedback. Use [accessibility](accessibility.md) for semantics and focus, and [content](content.md) for state language.

## Keep state truthful

Separate the editable draft, submitted value, pending operation, acknowledged result, and any newer unsaved work. A successful response for an older draft must not erase or mark a newer draft saved. Attach asynchronous results to the value, dependencies, and operation they concern.

| Situation | Useful behavior |
| --- | --- |
| First load | Indicate progress; there is no confirmed empty dataset yet. |
| No matching results | Explain the active scope and offer a recovery that preserves the subject. |
| Refresh | Retain usable content and place; distinguish old data from fresh data. |
| Failed refresh | Preserve useful previous data with accurate status and a supported next action. |
| Loading more | Keep loaded content and place feedback at the append boundary. |
| Mutation | Make the affected item or action pending without blocking unrelated work. |
| Unknown remote outcome | State what is known; reconcile or retry according to the service's actual contract. |

Abandoning an unsent change, aborting a request, and undoing a confirmed write are different operations. Local cancellation or a timeout does not establish that the server did nothing. Optimistic feedback needs a reconciliation policy that preserves newer and unrelated changes; an old whole-page snapshot is often too broad a rollback.

Sources: [Cloudscape loading and refreshing](https://cloudscape.design/patterns/general/loading-and-refreshing/), [React optimistic state](https://react.dev/reference/react/useOptimistic), [AWS on safe retries](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-apis/).

## Forms and verification

Choose error timing from the task. Submission-time validation suits many unfamiliar or multi-step services; familiar inline editors may use an explicit commit or blur. An incomplete answer being typed is different from a submitted invalid answer. Separate validation errors from failed availability checks, permissions, and network problems.

Preserve entered text independently from canonical values and formatted display. Accept harmless format variation where the domain permits it; do not guess ambiguous dates, identifiers, or units. Keep paste, autofill, password managers, and correction usable.

For conditional questions, decide separately whether hidden answers remain as drafts and whether they participate in validation or submission. A hidden region does not decide either policy. Keep simple follow-ups near the answer that reveals them; give substantial follow-up work its own structure.

For code entry, support whole-code paste and correction. Route automatic completion and explicit submission through the same pending-operation owner. A filled code is ready to verify; only the service response establishes verification. Keep expiry, failure, and retry understandable.

Sources: [GOV.UK validation](https://design-system.service.gov.uk/patterns/validation/), [question pages](https://design-system.service.gov.uk/patterns/question-pages/), [conditional radios](https://design-system.service.gov.uk/components/radios/#conditionally-revealing-a-related-question), [React Aria forms](https://react-aria.adobe.com/forms), [Base UI forms](https://base-ui.com/react/handbook/forms).

## Find, edit, and return

1. Establish the collection, query grouping, order, and selection scope. Make “selected” mean the same set in the count, action, and submitted operation.
2. Carry the relevant query and record identity into detail or editing. Keep a clear route back.
3. Preserve context through the operation. If an edit changes sort order or filter membership, explain the resulting movement or disappearance. Retain a usable focus destination if the initiating row is removed.
4. Return to a coherent collection. Reconcile selection, detail, and place with the actual outcome. Explain partial bulk results by completed and failed subsets.

A header checkbox may select the page, loaded items, or all matching records. Those are different contracts, especially with pagination and virtualization. Use stable identities and the service's supported scope. Preserve query grouping when editing or restoring filters: `(Error OR Warning) AND Europe` differs from `Error OR (Warning AND Europe)`.

Sources: [Cloudscape filtering](https://cloudscape.design/patterns/general/filter-patterns/), [filter persistence](https://cloudscape.design/patterns/general/filter-patterns/filter-persistence-in-collection-views/), [inline editing](https://cloudscape.design/patterns/resource-management/edit/inline-edit/), [React Aria selection](https://react-aria.adobe.com/selection).

## Reorder without losing the collection

Define whether movement orders a visible subset or the full collection, and whether the current sort permits manual ordering. Preserve hidden, unloaded, and newly added items; rendered indices cannot describe every persistence contract.

Keep item identity, provisional order, and confirmed order separate. Choose explicit or automatic saving and connect it to semantic movement events, including keyboard moves. Pointer release alone cannot own every input path. Preserve focus on the moved item and provide the supported cancellation and recovery actions.

When a save resolves, apply it to the corresponding revision. A delayed acknowledgement must not mark a newer order saved. Reconcile failures against additions and removals since the move began.

Source: [Motion Reorder](https://motion.dev/docs/react-reorder). Match the installed version and its event contract.

## Streaming and transient feedback

Keep the reader's scroll intent separate from message transport. Follow growing output while the reader chooses to follow; release automatic movement when they navigate into history. Provide a clear return-to-latest action and decide whether sending resumes following. Late images and wrapping changes must respect the same ownership.

Preserve drafts and queued items through stop, failure, retry, and acknowledgement. Define whether Stop affects the current response or the queue as well. Announce meaningful status changes without reading every arriving token.

Give each operation its own feedback identity. Pending feedback may become success or failure for that operation; durable results and recovery belong beside their content. A disappearing toast is insufficient as the only route to an important outcome.

Sources: [Fluid Functionalism message composition](https://www.fluidfunctionalism.com/docs/input-message.md), [Apple feedback](https://developer.apple.com/design/human-interface-guidelines/feedback), [Sonner](https://github.com/emilkowalski/sonner).

## Adapt an unfinished task

When a pane, container, language, or text size changes, preserve the current item, draft, meaningful selection, and return route. Keep state at the owner that survives the transition; hidden desktop/mobile copies can create competing editors. Ensure the focused field and necessary action remain reachable with the keyboard open. [Layout](layout.md) and [native guidance](native.md) cover these presentation boundaries.
