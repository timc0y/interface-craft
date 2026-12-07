# Design work with AI

Give an agent a concrete task, useful material, and precise design relationships. Treat generated work as a proposal to refine through the actual interface. These workflows adapt the sources below; they are not a measured guarantee that a particular prompt improves usability.

## Turn a brief into a usable direction

Start with the audience, task, screen or flow, available content, and product constraints. Supply real names, labels, quantities, assets, and important states where available. Keep unknowns visible instead of filling them with invented claims or testimonials.

Use [Resolve a direction](design.md#resolve-a-direction) for composition and alternatives. In the prompt, describe character through concrete relationships: dense comparison beside quiet navigation, prominent editorial imagery, or restrained chrome around a working document. “Premium,” “modern,” and “clean” alone leave most decisions open.

Sources: [Contra Frontier Design Benchmark](https://contralabs.com/research/frontier-design-benchmark), [Design Crit](https://contralabs.com/research/design-crit), [Taste](https://github.com/Leonxlnx/taste-skill), [Hallmark](https://github.com/Nutlope/hallmark). Their preferences and workflows inform judgment; they do not prescribe this product's visual language.

## Explore when alternatives converge

When a consequential choice remains open, use a bounded exploration pass if the user asks for materially different directions or generated alternatives keep repeating the same structure. Supply the actual task, content, constraints, settled choices and previous proposals. Distinguish approved requirements from incidental current choices. Keep the existing viable direction in the comparison without requiring every alternative to inherit the relationship being questioned.

Use verbalized sampling to generate complete candidates and their estimated response probabilities together under that brief. Include a plausible unconventional option. Describe the action or reading path, content relationship and decisive tradeoff at the detail needed to judge the choice; multiple finished implementations are not required. Vary the unresolved relationship through [Resolve a direction](design.md#resolve-a-direction). Recolouring one layout does not explore a structural question; a request about finish keeps the approved structure. Choose a batch small enough to inspect each candidate, with no fixed count.

Define each probability as a generated estimate from 0 to 1 for that response under the brief across the wider answer space. Do not rescale the listed estimates merely to make the shortlist sum to 1. These uncalibrated estimates establish neither correctness, usability nor likely success. Do not force tiny probability thresholds or rank candidates by rarity. Keep the estimates in the working comparison unless the user asks to inspect them; they are not product claims or confidence badges.

After generation, remove duplicates and constraint violations. Compare the remaining options and current direction with the same content, constraints and task criteria, using Design's contribution review. Choose a coherent direction and carry it through its actual content and states. Combining attractive parts can create a new interaction or hierarchy; assess that complete result rather than assuming it inherits each option's advantages. Keep the existing direction if none improves it, and stop when the choice is resolved. Routine corrections and settled decisions do not need this pass.

Source: [Verbalized Sampling, v1](https://arxiv.org/html/2510.01171v1), a prompting method studied on creative writing and other language tasks; introduced here through [George Nurijanian's post](https://x.com/nurijanian/status/2064318697431560232). The paper's diversity results do not establish usability gains for interface design, and the post's interpretation is not an additional empirical result.

## Use references for a specific relationship

Use [Translate a reference](design.md#translate-a-reference) to identify what transfers. Supply the source URL, observed screen/state, relevant date or revision, transferable relationship, and target region. Separate observed values from inferred reasons. A still image cannot establish the motion, accessibility, or hidden states of an interaction. Preserve the target product's content and system; source code permission does not automatically grant rights to referenced images or fonts.

Sources: [Misty](https://arxiv.org/html/2409.13900v3), [Agentic Design Review](https://arxiv.org/html/2508.10745v2), [Refero's reference guidance](https://github.com/referodesign/refero_skill).

## Make a visual correction precise

Give the agent:

- **Target:** the screen, state, region, and responsible component when known.
- **Change:** the alignment, grouping, scale, wrapping, emphasis, or behavior to improve.
- **Preserve:** content, neighboring relationships, interaction, or tokens that must survive.
- **Reference:** the relevant image, crop, annotation, source value, or original link.
- **Result:** the actual view or task that will make the correction understandable.

For example:

> On the results page, align row actions to a shared trailing edge. Keep full labels, selection, and the current data order. Use the attached crop for the spacing relationship, with our existing tokens. Show the result with the longest label and in the narrow container.

Add literal text, text bounds, palette, or an available asset only when it resolves uncertainty. Verify OCR and sampled values before treating them as exact. Annotate the affected region; a misplaced child may require a parent layout change. Use a before/after sketch when the intended spatial relationship is hard to express.

Compare the correction in equivalent content, viewport, theme, font, and state. Use the ordinary [contribution review](design.md#review-what-each-layer-contributes) to catch redundant framing, unsupported states and builder-facing copy. Follow the affected action when behavior changed. Fix the responsible owner before adding further cosmetic compensations.

Sources: [WidgetGen](https://arxiv.org/html/2608.12611v1) studies selective grounding for static widgets; [designer-feedback research](https://arxiv.org/html/2509.16779v2) studies trained models and localized feedback. Those research settings do not establish prompt-only gains in complete product tasks.

## Transfer design context

Carry the hierarchy, literal content, actual assets, relevant styles, and constraints alongside the source view. Translate coordinates into grouping, alignment, sizing, and reflow relationships. Preserve the existing editable owner rather than creating a competing token file.

| Information | Keep explicit |
| --- | --- |
| Role and value | Text role, font, weight, leading, color expression, spacing, or surface meaning. |
| Owner | Source token, alias, component variant, or source file when known. |
| Scope | Page, viewport, theme, state, and content represented. |
| Reasoning | Observed relationship, inferred explanation, or proposed extension. |
| Gaps | Unseen breakpoints, interactions, status colors, or missing assets. |

A screenshot leaves original token names, aliases, and owners unknown. Similar colors do not establish one semantic role. Retain opacity and backdrop information when converting colors.

Inspect what the receiving tool actually accepts. A filename such as `DESIGN.md` does not guarantee a shared format. Preserve aliases and identify dropped fields where an export supports only part of the system. Judge the transfer through a representative consuming surface with realistic content and adaptation.

Sources: [Figma2Code](https://arxiv.org/html/2604.13648v1), [Google DESIGN.md](https://github.com/google-labs-code/design.md), [Stitch skills](https://github.com/google-labs-code/stitch-skills). Code ratios and parsed exports are limited proxies for responsive, maintainable interfaces.

## Use research without turning it into rules

Separate visual preference, similarity to a reference, functional completion, accessibility, and maintenance. A study or benchmark may address only one. Keep its model versions, task type, evaluator, and relevant limitations attached to the claim; avoid fixed model rankings or merging results from different cohorts.

Select an existing tool for the question it can answer. Read source material for guidance without installing every linked skill. Use a visual review for composition, implementation context for ownership, and the actual task for behavior. Keep final decisions and source links in the product's existing design context.

Further reading: [Contra research](https://contralabs.com/research), [Apple generative AI](https://developer.apple.com/design/human-interface-guidelines/generative-ai), and the [source directory](sources.md).
