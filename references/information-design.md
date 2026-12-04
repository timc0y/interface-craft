# Information design

Choose the form from the reader's question and the actual relationship. Preserve
facts, units, conditions and useful distinctions when making the presentation
shorter or more visual.

[Representation](#choose-a-representation) · [Comparisons](#make-comparisons-trustworthy) ·
[Charts](#encode-numbers-clearly) · [Data access](#offer-the-right-access-to-data) ·
[Progress](#use-processes-and-progress-honestly) · [Detail and diagrams](#preserve-meaning-in-detail-and-diagrams)

## Choose a representation

| Reader's job | Useful form |
| --- | --- |
| Scan peer ideas | A labelled list or aligned rows. |
| Look up one entity's attributes | A description list with associated terms and values. |
| Compare options against shared criteria | A table or aligned comparison. |
| Compare quantities or trends | A suitable chart, with exact values available when needed. |
| Complete actions | Steps when order matters; a task list when work can be resumed flexibly. |
| Understand events, dependencies or branches | A timeline or small diagram with real conditions. |
| Inspect a change | Matched views with the same scale, content and state. |
| Understand a part of an object | An annotated image or schematic. |
| Read supplementary explanation | A specifically named disclosure. |

Make supported decisive relationships explicit. Reducing a calculation or
comparison can help, but preserve individual lookups that the task also needs.
Keep established grouping, ordering and parent-child meaning unless changing
them is the design decision. [Larkin and Simon](https://mechanism.ucsd.edu/bill/teaching/F12/cs200/Readings/larkin.whyadiagramissometimesworth.1987.pdf)
explain the work a representation can remove;
[Bret Victor's Magic Ink](https://worrydream.com/MagicInk/) offers interface examples.

Prominence should follow decision value. A large balance may determine the next
action; a strip of decorative counts may merely repeat ordinary facts. Retain
prose for exact wording and sustained argument.

## Make comparisons trustworthy

Establish shared criteria before selecting cards or a table. Keep material
conditions beside price and features. Distinguish unknown, unavailable, zero
and not applicable. Use one dataset across responsive arrangements.

Preserve table headers and associations. Use contained scrolling when stacking
would force memory between alternatives; use labelled stacked records when
complete per-record reading matters more. [USWDS tables](https://designsystem.digital.gov/components/table/#guidance)
and [WAI table guidance](https://www.w3.org/WAI/tutorials/tables/)
explain the alternatives. [Layout](layout.md) owns the adaptation.

Sort by underlying values, not formatted strings such as “£1.2m”. Define where
missing values go, retain exact values when rounding obscures differences, and
keep dates and locale formatting consistent. Shared units or periods may move
to a heading only when they apply to the whole group.

## Encode numbers clearly

Begin with the question and retain measure, unit, period, denominator, source
and material uncertainty. For bars or columns encoding magnitude by length, use
a zero baseline; other chart forms have different scale decisions.
[Datawrapper explains the distinction](https://www.datawrapper.de/academy/why-our-column-and-bar-charts-start-at-zero).
Use consistent domains for comparable panels and do not imply precision the
source does not provide.

Keep missing observations separate from zero. An observed subtotal from partial
data is not a complete total; a set with no observations has no observed total.
Do not turn incomplete coverage into a precise headline.

If uncertainty could change the comparison, let it change the claim or visual
representation. A small disclaimer may be insufficient.
[ONS uncertainty guidance](https://service-manual.ons.gov.uk/data-visualisation/guidance/showing-uncertainty-in-charts)
provides examples. Add annotations to supported events, ranges or thresholds;
an arrow must not imply causation the data cannot establish.

Place a few labels near their marks when they remain readable. Use a legend
where direct labels collide or where it serves interaction. Remove competing
frames and redundant captions while keeping useful scales, baselines and units.
Printed values and bars can serve exact lookup and shape comparison together;
they are not automatically redundant. See the
[FT Visual Vocabulary](https://github.com/Financial-Times/chart-doctor/tree/main/visual-vocabulary)
for further form choices.

## Offer the right access to data

Support the questions people need to answer:

- **Understand the finding:** give a concise supported summary with its scope.
- **Look up an exact value:** provide labelled values or a semantic table.
- **Explore:** provide meaningful group, series or item navigation and reachable
  equivalents for visual controls.

These modes do different jobs. A downloadable file alone may not provide the
same usable task. A static explanation need not become a full interactive
application. [Lundgard and Satyanarayan's description model](https://vis.mit.edu/pubs/vis-text-model/)
distinguishes encoding, comparisons, patterns and outside context.

Keep chart, summary and table on the same data version and filter scope.
Preserve the focused entity when it survives an update and provide a sensible
successor when it disappears. Dense exploration needs routes through groups,
not a forced Tab stop on every mark. [Olli](https://umwelt-data.github.io/olli/using/)
shows possible navigation and description mechanisms.

Keep structured descriptions directly navigable: an `aria-describedby`
association flattens their structure into text.
[WAI complex-image guidance](https://www.w3.org/WAI/tutorials/images/complex/)
explains useful alternatives. See [accessibility](accessibility.md) for broader
input and semantic requirements.

## Use processes and progress honestly

Number real ordered actions. Use timelines for chronology and arrows for defined
dependencies; do not imply sequence between peers. In resumable work, distinguish
saved, valid and ready. Filled fields may not mean the person has finished
researching or reviewing a section.
[GOV.UK's task-completion pattern](https://design-system.service.gov.uk/patterns/complete-multiple-tasks/)
shows explicit readiness without confusing it with final submission.

Show known completed/total counts when useful, without inventing an ETA. If no
total or completion model exists, show activity rather than a fabricated
percentage. Background and AI tasks should report observable operations and
outcomes; cycling “thinking” labels do not establish real stages.

## Preserve meaning in detail and diagrams

Keep conditions, errors and required instructions visible. Optional detail can
sit behind a specific summary; repeated comparison may deserve a side preview;
substantial editing may need its own destination. Retain item identity and a clear
return path. [GOV.UK details](https://design-system.service.gov.uk/components/details/)
and [Cloudscape split view](https://cloudscape.design/patterns/resource-management/view/split-view/)
provide concrete patterns.

For diagrams, define arrow meaning, node roles and conditions before arranging
boxes. Simplification may group detail but must preserve dependencies, meaningful
boundaries and reachable outcomes. Use overview/detail when needed instead of
shrinking labels. Keep maintained diagrams editable and explanatory text
available. [Diagram Design's import method](https://github.com/cathrynlavery/diagram-design/blob/f6db0decea96de66b901331a0f79a8d4b147ebae/skills/diagram-design/SKILL.md)
offers a source for this semantic approach.
