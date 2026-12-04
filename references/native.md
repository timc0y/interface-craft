# Native interfaces

Use the platform's controls, navigation, text scaling, and state owners. Choose guidance for the supported OS and input mode. Apple points, Android dp, and CSS pixels are different units; translate relationships and behavior deliberately.

## Choose the presentation by its job

Destination navigation, supporting inspection, alternate views, and temporary modal commitment express different relationships. A sheet is useful for a bounded task; it should not hide how to return to the wider flow. When a supporting pane becomes a compact destination, preserve its subject and a coherent route back.

For list-detail interfaces, keep the selected item, detail content, and navigation history in agreement. Decide what Back or dismissal does at each presentation size. A detail placeholder should not imply a selected destination that no longer exists.

Sources: Apple [layout](https://developer.apple.com/design/human-interface-guidelines/layout), [sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars), [panels](https://developer.apple.com/design/human-interface-guidelines/panels), [modality](https://developer.apple.com/design/human-interface-guidelines/modality); Android [canonical layouts](https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts).

## Carry an unfinished task across adaptation

1. Identify the current content, canonical value, uncommitted text, selection, focus, scroll position, and return route that matter to the task.
2. Map what becomes a destination, supporting pane, or temporary presentation when space or text size changes.
3. Keep the relevant state owner stable and use the platform's supported layout/navigation mechanisms.
4. Continue the task after the transition. Preserve the meaningful draft and selection; resolve focus, caret, and Back behavior independently of the bound value.

In SwiftUI, `AnyLayout` can change arrangement while preserving subview state when identity is stable. This is useful when larger text moves an action beneath an editor. It does not by itself establish focus, caret, or persistence. Prefer a surviving editor to separately maintained compact and expanded copies.

For Android list-detail layouts, use the scaffold's content key and navigation policy to express the actual task. Restore content-specific position; an unrelated global scroll offset is rarely a useful return location.

Sources: [SwiftUI AnyLayout](https://developer.apple.com/documentation/SwiftUI/AnyLayout), [Android adaptive list-detail](https://developer.android.com/develop/ui/compose/layouts/adaptive/list-detail), Apple [multitasking](https://developer.apple.com/design/human-interface-guidelines/multitasking) and [focus and selection](https://developer.apple.com/design/human-interface-guidelines/focus-and-selection).

## Give insets and scrolling clear owners

Trace which scaffold, scroll view, or panel already handles system bars, cutouts, safe areas, and the keyboard. Backgrounds and interactive content can need different edges. Avoid adding keyboard clearance twice through both the scaffold and a child.

Keep the focused field, its error or help, and the necessary action reachable in the relevant scroll container. Use supported inset-aware APIs and their consumption rules. In Compose, inset padding modifiers account for already-consumed insets; raw values plus arbitrary padding do not provide the same relationship.

Sources: [Compose insets](https://developer.android.com/develop/ui/compose/system/insets-ui), [Android Back](https://developer.android.com/guide/navigation/custom-back), Apple [layout](https://developer.apple.com/design/human-interface-guidelines/layout).

## Preserve legibility and platform character

Let larger text change the arrangement before shrinking essential text to preserve a compact frame. Use system text roles and semantic controls where appropriate. Keep touch targets, visible marks, and focus treatment distinct: a small icon can have a larger operable area.

Adapt materials and semantic colors to the actual background, appearance, increased contrast, and reduced transparency settings. A translucent panel over a photograph has different legibility demands from the same panel over a flat canvas. Retain the native control's behavior when adding product-specific surface treatment.

Shared rows may draw the same content while their callers own different actions and accessible names. Keep domain values independent of display formatting; changing a measurement unit must not reduce the precision of untouched data. [Components](components.md) covers that ownership.

Sources: Apple [accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility), [typography](https://developer.apple.com/design/human-interface-guidelines/typography), [color](https://developer.apple.com/design/human-interface-guidelines/color), [materials](https://developer.apple.com/design/human-interface-guidelines/materials); [Android accessibility](https://developer.android.com/guide/topics/ui/accessibility/apps).

## Improve responsiveness from an observed interaction

For a reproducible SwiftUI slowdown, profile the affected interaction with the supported Instruments tools. Distinguish one expensive update from many unnecessary updates, then trace its dependency or layout cause. Change the responsible owner and compare the same interaction again. Preserve behavior while improving its responsiveness; a static preview cannot establish gesture feel or device performance.

Source: [Apple's SwiftUI performance guidance](https://developer.apple.com/documentation/xcode/understanding-and-improving-swiftui-performance).

The [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) remain the primary route for platform-specific topics, including widgets, input, spatial interfaces, and system integrations. [Sources](sources.md) links the retained detailed reading context.
