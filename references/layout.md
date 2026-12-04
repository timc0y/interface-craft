# Layout and adaptation

Choose an arrangement that preserves the relationships needed for the task.
Adapt when available space, content or input changes those relationships.

[Structure](#choose-a-layout-relationship) · [Space](#give-text-and-controls-usable-space) ·
[Adaptation](#adapt-at-the-actual-constraint) · [Density](#keep-density-useful) ·
[Task continuity](#preserve-an-unfinished-task) · [Scrolling](#keep-scrolling-and-the-keyboard-coherent)

## Choose a layout relationship

| Relationship | Useful structure |
| --- | --- |
| A reading or action sequence | A stack with spacing that expresses grouping. |
| Peer controls, tags or actions | A wrapping cluster with meaningful order. |
| Supporting information beside a main task | A sidebar that yields when the main region loses usable width. |
| A small set that must remain comparable | A deliberate row-to-column switch, avoiding an accidental featured last item. |
| Repeated records | A grid, list or table selected by the comparison people need. |
| Sustained argument with evidence | A reading column with images, tables or figures beside the relevant claim. |

[Every Layout](https://every-layout.dev/layouts/) explains intrinsic relationships,
including the [Sidebar](https://every-layout.dev/layouts/sidebar/) and
[Switcher](https://every-layout.dev/layouts/switcher/). Choose by content rather
than a device label. A component in a narrow desktop panel can need the same
adaptation as one on a phone.

Keep reading order meaningful in the document itself. Visual reordering should
not make keyboard and spoken navigation contradict the visible task. Preserve
relationships between labels, values, conditions and actions as rows wrap.

## Give text and controls usable space

Find the constraint that causes pressure before changing type or copy. Common
causes include fixed heights, intrinsic minimum widths, a crowded grid track,
unbreakable values, oversized icons or a wrapper that owns the wrong width.

Allow a flexible text child to shrink where appropriate, for example with
`min-inline-size: 0`, while retaining deliberate scrolling for a real comparison.
Use `minmax(0, 1fr)` where a grid track should surrender intrinsic width. Let rows
grow for wrapped labels, instructions and errors. Give long URLs and identifiers
an explicit overflow policy; do not apply word breaking indiscriminately to prose.
[Defensive CSS](https://defensivecss.dev/tips/) collects these specific failure modes.

Set reading width on the text block that needs it. A caption, page title and
table need not inherit one global measure. Align meaningful edges and baselines;
equal rectangles do not guarantee optical alignment. See
[typography and color](typography.md) for type roles and small craft details.

## Adapt at the actual constraint

Watch where the composition stops serving its task: a main pane becomes too
narrow, compared values separate, labels collide or necessary actions become
unreachable. That is the reason to change arrangement. Avoid collapsing early
when an intermediate layout preserves useful simultaneous information.
[Ahmad Shadeed's breakpoint article](https://ishadeed.com/article/too-early-breakpoint/)
and [section-layout examples](https://ishadeed.com/article/modern-css-section-layout/)
show how content can drive those decisions.

Use [container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Containment/Container_queries)
when a reusable component should react to its own space;
use viewport queries for page-wide relationships. Keep a usable underlying
layout for the supported browser baseline. A query threshold is a boundary to
inspect, not a claim that every width on either side works.

Preserve comparison deliberately. A table may need contained horizontal
scrolling when stacking would force people to remember earlier values. For
record-by-record reading, a stack with persistent labels can work better.
Frozen columns must leave room for the remaining fields after enlargement.
[Information design](information-design.md) owns the choice of representation.

## Keep density useful

Tune row padding, group spacing and competing emphasis with content and type held
steady. Compact does not mean tiny text, clipped errors or crowded targets.
Remove repeated chrome before removing information that needs simultaneous
comparison. A public form and an operational table can share foundations while
using different density.

Resolve recurring density at its component owner. Add a density preference only
when the product needs one; a single awkward row is usually a local problem.
[Cloudscape's density model](https://cloudscape.design/foundation/visual-foundation/content-density/)
describes exceptions for reading, help and errors, while
[Linear's refresh](https://linear.app/now/behind-the-latest-design-refresh)
illustrates changing emphasis without discarding useful density.

## Preserve an unfinished task

When panes move, collapse or become destinations, keep the task's identity and
state owner stable. Preserve the draft, selection, current record, query and
return context. Rendering two independent stateful controls for two layouts can
split that ownership.

Carry the same unfinished task through the change: edit a long value, enlarge
text, change the available width, then continue. Use actual languages, plural
forms and directionality. Repositioning is successful when the person can finish
the work and understand where it went, not merely when the new boxes fit.
[Native](native.md) covers platform pane and navigation adaptation.

## Keep scrolling and the keyboard coherent

Identify the page or panel that scrolls and the owner of sticky controls and
insets. Constrained flex/grid scroll children may need `min-block-size: 0`.
Reserve image space from its real aspect ratio; late media should not displace
the active task unnecessarily.

A mobile keyboard may shrink the
[visual viewport](https://developer.mozilla.org/en-US/docs/Web/API/VisualViewport)
without resizing the layout viewport. Replacing `100vh` with `100dvh` alone does
not guarantee reachable dialog actions. Follow the supported browser's
[viewport policy](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport),
count safe-area and keyboard clearance once, and keep the last field, its error
and required action reachable within the right scroll container. Add scripted
compensation only where the native layout leaves a real gap; preserve zoom.

For streaming or refreshed content, respect the reader's scroll intent.
[Interaction](interaction.md) owns follow mode, new-content indicators and
restoring the reader's place.
