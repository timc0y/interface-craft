# Sources

Use these originals to deepen a specific design decision. The focused guides are Interface Craft's synthesis; an author's house style, benchmark result or library default does not become a universal rule. Standards, practitioner accounts and research studies serve different purposes. Match implementation details to the project's version and platform.

## Contents

- [Design judgement](#design-judgement)
- [Layout, type and color](#layout-type-and-color)
- [Interaction and motion](#interaction-and-motion)
- [Content, attention and navigation](#content-attention-and-navigation)
- [Accessibility](#accessibility)
- [Components and systems](#components-and-systems)
- [Information design](#information-design)
- [Native interfaces](#native-interfaces)
- [AI-assisted design](#ai-assisted-design)
- [Source collections](#source-collections)
- [Source context](#source-context)

## Design judgement

Apply through [Design](design.md) and [Layout](layout.md).

| Source | Read for |
| --- | --- |
| [Dan Mall — Art Direction and Design](https://alistapart.com/article/art-direction-and-design/) | Expressing a subject through composition and presentation. |
| [Rauno Freiberg — Contrasting Aesthetics](https://rauno.me/craft/contrasting-aesthetics) | Deliberate contrasts within a coherent visual direction. |
| [Emil Kowalski — Developing Taste](https://emilkowal.ski/ui/developing-taste) | Studying and naming the relationships behind a preference. |
| [Frank Chimero — The Web's Grain](https://frankchimero.com/blog/2015/the-webs-grain/) | Composing variable material instead of preserving a fixed artboard. |
| [Refactoring UI — Steve Schoger and Adam Wathan](https://refactoringui.com/) | Hierarchy, alignment and emphasis; public examples or material you own. |
| [TypeUI — UI Foundations](https://www.typeui.sh/ui-foundations/configurator) | Public examples of foundational relationships; public previews do not include paid material. |
| [Matt D. Smith — Shift Nudge](https://shiftnudge.com/skill) | Design critique questions. The original has its own sharing terms. |
| [Lee et al. — Interactive Example Galleries](https://hci.stanford.edu/publications/2010/examples/lee-chi2010-examples.pdf) | Human reference browsing and design judgement. |
| [Dow et al. — Parallel Prototyping](https://hci.stanford.edu/publications/2010/parallel-prototyping/ParallelPrototyping2010-final.pdf) | Comparing alternatives and feedback timing; no fixed variant quota. |
| [Tohidi et al. — Testing Many](https://www.billbuxton.com/rightDesign.pdf) | How multiple alternatives change the feedback people give. |
| [Smith, Ward and Schumacher — Example conformity](https://link.springer.com/content/pdf/10.3758/BF03202751.pdf) · [Marsh, Landau and Hicks — Creativity measures](https://link.springer.com/content/pdf/10.3758/BF03201091.pdf) | Feature inheritance and creative quality are different outcomes. |
| [Gentner, Loewenstein and Thompson — Learning through comparison](https://groups.psych.northwestern.edu/gentner/papers/GentnerLoewensteinThompson03.pdf) | Extracting relationships rather than incidental features. Human studies do not establish agent learning. |
| [Chrysikou and Weisberg — Following the Wrong Footsteps](https://www.chrysikoulab.com/_files/ugd/899509_d38e2f47e2c9415d871efab47a8c95c5.pdf) | Conditions that affect avoidance of problematic reference features. |
| [Benji Taylor — Stageshow](https://benji.org/stageshow) | Product stories, stable anchors and visible cause and consequence. |
| [Noah Raford — Art Direct](https://github.com/nraford7/art-direct/tree/2b2c4506abbe9839c36a52728f1a0f9a98c0b5f9) | Giving images a communication job, framing and coherent set direction. |

## Layout, type and color

Apply through [Layout](layout.md) and [Typography](typography.md).

| Source | Read for |
| --- | --- |
| [Every Layout — Heydon Pickering and Andy Bell](https://every-layout.dev/layouts/) | Intrinsic composition patterns; [Sidebar](https://every-layout.dev/layouts/sidebar/) and [Switcher](https://every-layout.dev/layouts/switcher/) explain relationships. |
| [Ahmad Shadeed — Responsive Design](https://ishadeed.com/article/responsive-design/) | Responding to content, container and user preferences. |
| [Shadeed — Too Early Breakpoint](https://ishadeed.com/article/too-early-breakpoint/) | Moving a layout boundary when its content actually requires it. |
| [Shadeed — Modern CSS Section Layout](https://ishadeed.com/article/modern-css-section-layout/) · [FIFA Subgrid](https://ishadeed.com/article/fifa-layout/) | Shared alignment, child sizing pressure and section structure. |
| [Shadeed — Defensive CSS](https://defensivecss.dev/tips/) | Overflow, flex/grid minimums, long text and media sizing. |
| [Tim Brown — What is Typesetting?](https://alistapart.com/article/flexible-typesetting/) | Type's reading, attention and organisation jobs. |
| [Matthew Butterick — Headings](https://practicaltypography.com/headings.html) · [Line length](https://practicaltypography.com/line-length.html) | A useful outline and reading measure. |
| [Utopia — Fluid Type](https://utopia.fyi/type/calculator/) · [Trys Mudford — Zoom considerations](https://www.trysmudford.com/blog/utopia-wcag-warnings/) | Candidate scales and the limits of viewport-dependent sizing. |
| [WebKit — Better typography with text-wrap pretty](https://webkit.org/blog/16547/better-typography-with-text-wrap-pretty/) | Wrapping choices and the footprint of paragraphs and headings. |
| [web.dev — Font best practices](https://web.dev/articles/font-best-practices) | Font delivery, fallback and layout shifts. |
| [web.dev — Variable fonts](https://web.dev/articles/variable-fonts#using_custom_axes) · [CSS Fonts 4](https://www.w3.org/TR/css-fonts-4/#font-variation-settings-def) | Actual axes, grade versus weight and variation ownership. |
| [Jakub Krehel — Better Typography](https://github.com/jakubkrehel/skills/blob/592aedc44d7d5b3e29740984252902f3e5402a1c/skills/better-typography/SKILL.md) | Font roles, wrapping and optical detail. |
| [Jakub Krehel — Better Colors](https://github.com/jakubkrehel/skills/blob/main/skills/better-colors/SKILL.md) · [OKLCH](https://github.com/jakubkrehel/oklch-skill) | Palette relationships, semantic roles and gamut. |
| [Color.js](https://github.com/color-js/color.js/tree/f952b6bb959749c46a87ad189f0028b3eb5b5f05) | Explicit color spaces, gamut mapping and contrast algorithms. |
| [Cheng Lou — Pretext](https://github.com/chenglou/pretext/blob/0d102a5cd933611e86a7e60bda7b4baa5995c6b0/README.md) | Prepared text measurement and irregular line exclusions. |
| [Josh W. Comeau — Designing Beautiful Shadows](https://www.joshwcomeau.com/css/designing-shadows/) | Coherent light, elevation and surface relationships. |
| [Kosta — Tactile Design](https://kosta.fyi/skills/tactile-design) | Parent-relative surfaces and control feedback; style choices remain contextual. |

## Interaction and motion

Apply through [Interaction](interaction.md) and [Motion](motion.md).

| Source | Read for |
| --- | --- |
| [Rauno Freiberg — Invisible Details of Interaction Design](https://rauno.me/craft/interaction-design) · [Depth](https://rauno.me/craft/depth) | Responsive gestures, repetition and continuity across layers. |
| [Emil Kowalski — Building a drawer component](https://emilkowal.ski/ui/building-a-drawer-component) | Manipulation, release and interaction tradeoffs. |
| [Micka Touillaud — Fluid Functionalism](https://github.com/mickadesign/fluid-functionalism/tree/033f95e71ea0e03ddb926b8116b8ab2c39fc7882) | Stable geometry, continuous feedback, contextual surfaces and streaming. |
| [Hutchins, Hollan and Norman — Direct Manipulation Interfaces](https://vis.csail.mit.edu/classes/6.859/readings/pdfs/Hutchins-DirectManipulationInterfaces.pdf) | Directness, task representation and precision/repetition limits. |
| [Alex Reardon — Beautiful interactions](https://medium.com/@alexandereardon/beautiful-interactions-8f67502ccf73) | Drag geometry and accepting a second action before animation settles. |
| [Wensveen et al. — Interaction Frogger](https://designdrone.nl/wp-content/uploads/publications/2004wensdis_inte.pdf) | Feedforward, feedback and achieved function. |
| [Bellotti et al. — Making Sense of Sensing Systems](https://sites.cc.gatech.edu/people/home/keith/pubs/chi2002-sensing.pdf) | Input target, system attention, response and recovery. |
| [Motion — Transitions](https://motion.dev/docs/react-transitions) · [Layout animations](https://motion.dev/docs/react-layout-animations) | Timing, shared identity and layout transitions for the installed API. |
| [Motion — Performance](https://motion.dev/docs/performance) | Conditional acceleration and rendering costs; no blanket GPU guarantee. |
| [React — ViewTransition](https://react.dev/reference/react/ViewTransition) | Transition boundaries, identity and mount timing. |
| [GSAP — Focused skills](https://github.com/greensock/gsap-skills/tree/aed9cfd3277740755f6bfc1155c7aa645403b760) | Timelines, responsive ownership and cleanup. |
| [Floating UI — Hover](https://floating-ui.com/docs/usehover) · [Focus manager](https://floating-ui.com/docs/floatingfocusmanager) | Pointer traversal and modal/nonmodal focus behavior. |
| [Raphael Salaja — Sounds on the Web](https://www.userinterface.wiki/sounds-on-the-web) · [Generating Sounds with AI](https://www.userinterface.wiki/generating-sounds-with-ai) | Optional audible feedback alongside a complete silent experience. |
| [GOV.UK — Validation](https://design-system.service.gov.uk/patterns/validation/) · [React Aria — Forms](https://react-aria.adobe.com/forms) · [Base UI — Forms](https://base-ui.com/react/handbook/forms) | Different error-exposure and submission policies; choose for the actual task. |

## Content, attention and navigation

Apply through [Content](content.md), [Interaction](interaction.md) and the [dictionary](../dictionary.md).

| Source | Read for |
| --- | --- |
| [GDS — Understand content design](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/plan-manage-content/understand-content-design/) | Content form, amount and placement from the person's need. |
| [Nicole Fenton — Interface Writing](https://www.nicolefenton.com/interface-writing/) | Labels, instructions and consequences as part of interaction. |
| [Jakub Krehel — Better Writing](https://github.com/jakubkrehel/skills/blob/592aedc44d7d5b3e29740984252902f3e5402a1c/skills/better-writing/SKILL.md) | Concrete labels and state copy. |
| [NN/g — Ten usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) | A vocabulary for visibility, control, consistency and recovery. |
| [NN/g — Layer-cake scanning](https://www.nngroup.com/articles/layer-cake-pattern-scanning/) | Descriptive headings and locating answers. |
| [NN/g — Task-dependent scanning](https://www.nngroup.com/articles/eyetracking-tasks-efficient-scanning/) | Why the same page attracts different attention for different jobs. |
| [Wolfe — Guided Search 6.0](https://search.bwh.harvard.edu/new/pubs/Wolfe2021_GS6.pdf) | Attention guided by goals, history, scene meaning and salience. |
| [Buscher, Cutrell and Morris — Web eye tracking](https://www.microsoft.com/en-us/research/wp-content/uploads/2009/04/WebEyeTracking_CHI2009.pdf) | Distinguishing finding, recognition and reading under studied conditions. |
| [Wharton et al. — Cognitive walkthrough](https://www.colorado.edu/ics/sites/default/files/attached-files/93-07.pdf) | Whether an unfamiliar action and its outcome are discoverable. |
| [GOV.UK — Question pages](https://design-system.service.gov.uk/patterns/question-pages/) · [Complete multiple tasks](https://design-system.service.gov.uk/patterns/complete-multiple-tasks/) | Question scope, saved answers and explicit readiness. |
| [Cloudscape — Filtering patterns](https://cloudscape.design/patterns/general/filter-patterns/) | Query grouping, scope and saved filter behavior. |
| [Learnmore-smart — Software Craft Glossary](https://github.com/Learnmore-smart/software-craft-glossary/tree/271e8b31536e33eacd036d8a15590e7d75df1d4e) | Vocabulary for timing, state, failure and evidence. Definitions require their underlying mechanism. |

## Accessibility

Apply through [Accessibility](accessibility.md). WCAG requirements, explanatory material and APG interaction patterns have distinct status.

| Source | Read for |
| --- | --- |
| [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Normative web accessibility success criteria and exceptions. |
| [WAI — Page structure](https://www.w3.org/WAI/tutorials/page-structure/headings/) | Meaningful heading hierarchy and document navigation. |
| [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/about/introduction/) · [Keyboard interface](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/) | Established widget semantics and keyboard conventions. |
| [APG — Grid](https://www.w3.org/WAI/ARIA/apg/patterns/grid/) | Distinguishing a navigable interactive grid from a data table. |
| [WCAG — Contrast minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) | Text contrast, large-text units and applicable exceptions. |
| [WCAG — Target size minimum](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) | Target sizing and spacing with explicit exceptions. |
| [WCAG — Consistent help](https://www.w3.org/WAI/WCAG22/Understanding/consistent-help.html) | Keeping repeated help mechanisms in a consistent relative order. |
| [W3C — Making Content Usable for People with Cognitive and Learning Disabilities](https://www.w3.org/TR/coga-usable/) | Informative patterns for comprehension, memory and recovery. |
| [GOV.UK — Error summary](https://design-system.service.gov.uk/components/error-summary/) | Clear error destinations and actionable correction. |
| [WAI — Complex images](https://www.w3.org/WAI/tutorials/images/complex/) | Descriptions that preserve the meaning of charts and diagrams. |
| [MDN — KeyboardEvent.isComposing](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/isComposing) | Preserving text composition when handling commands. |
| [Apple — Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) · [VoiceOver](https://developer.apple.com/design/human-interface-guidelines/voiceover) | Native accessibility and platform interaction. |
| [Android — Make apps more accessible](https://developer.android.com/guide/topics/ui/accessibility/apps) | Native semantics, input and accessible interaction. |

## Components and systems

Apply through [Components](components.md).

| Source | Read for |
| --- | --- |
| [Sandi Metz — The Wrong Abstraction](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction) | When similar-looking cases should not share behavior. |
| [Vercel — Composition Patterns](https://github.com/vercel-labs/agent-skills/blob/1a2c79d4e6c4a2283dc2c614b6538cbe1ed5ca62/skills/composition-patterns/AGENTS.md) | Feature variants, compound components and state boundaries. |
| [GOV.UK — Contribution criteria](https://design-system.service.gov.uk/community/contribution-criteria/) · [Component lifecycle](https://design-system.service.gov.uk/community/component-lifecycle-statuses/) | Shared need, support status and deliberate retirement. |
| [Carbon — Component checklist](https://www.carbondesignsystem.com/getting-started/contributing/component-checklist) | States, content, APIs and migration context. |
| [Design Tokens Community Group — Format 2025.10](https://www.designtokens.org/TR/2025.10/format/) | Typed token values, aliases and interchange. |
| [Style Dictionary — DTCG](https://styledictionary.com/info/dtcg/) | Token transformation and export boundaries. |
| [Figma — Code Connect](https://developers.figma.com/docs/code-connect/) · [MCP](https://developers.figma.com/docs/figma-mcp-server/) | Design-to-code context and actual component mappings. |
| [Google — DESIGN.md](https://github.com/google-labs-code/design.md) | A destination-specific design-context format. |
| [shadcn/ui — Documentation](https://ui.shadcn.com/docs) | The project's actual wrappers, composition and registry conventions. |
| [React Aria — Author guidance](https://react-aria.adobe.com/ai) | Component contracts, localization and accessible behavior. |
| [Base UI — Accessibility](https://base-ui.com/react/overview/accessibility) | Primitive behavior and the application author's responsibilities. |
| [Radix — Composition](https://www.radix-ui.com/primitives/docs/guides/composition) | Prop, event, ref and element ownership. |
| [Coss UI — Documentation](https://coss.com/ui/docs) | Component composition and usage in its design system. |
| [TanStack Table — Overview](https://tanstack.com/table/latest/docs/overview) | Data models, selection and collection scope; use installed-major documentation. |
| [ibelick — Design-system reconstruction](https://github.com/ibelick/ui-skills/blob/1a2f2bf91b18365abc102b67400f48ab1046b449/skills/create-design-md/SKILL.md) | Observed values versus documented intent and existing owners. |
| [mblode — Design-system extraction](https://github.com/mblode/agent-skills/blob/f0b5cd4fc28a3598ecc01a8e480ea64c8a92d0c3/skills/ui-design/references/design-system-extract.md) | Finding the theme source, used scales and deliberate exceptions. |

## Information design

Apply through [Information design](information-design.md).

| Source | Read for |
| --- | --- |
| [Bret Victor — Magic Ink](https://worrydream.com/MagicInk/) | Organising information around the reader's question. |
| [Larkin and Simon — Why a Diagram is (Sometimes) Worth Ten Thousand Words](https://mechanism.ucsd.edu/bill/teaching/F12/cs200/Readings/larkin.whyadiagramissometimesworth.1987.pdf) | Search, recognition and inference in different representations. |
| [GOV.UK — Summary list](https://design-system.service.gov.uk/components/summary-list/) | Associated terms and values about one entity. |
| [USWDS — Tables](https://designsystem.digital.gov/components/table/) · [Cloudscape — Content density](https://cloudscape.design/foundation/visual-foundation/content-density/) | Cross-record comparison and density tied to reading and interaction. |
| [Cloudscape — Split view](https://cloudscape.design/patterns/resource-management/view/split-view/) · [GOV.UK — Task list](https://design-system.service.gov.uk/components/task-list/) | Detail alongside a collection and independently resumable work. |
| [Datawrapper — Chart types guide](https://www.datawrapper.de/blog/chart-types-guide) · [Financial Times — Visual Vocabulary](https://github.com/Financial-Times/chart-doctor/blob/main/visual-vocabulary/README.md) | Choosing a form for ranking, distribution, change or relationship. |
| [ONS — Chart elements](https://service-manual.ons.gov.uk/data-visualisation/build-specifications/chart-elements) · [Annotations](https://service-manual.ons.gov.uk/data-visualisation/guidance/annotations) | Direct labels, supported events and retained small-screen meaning. |
| [Lundgard and Satyanarayan — Accessible Visualization via Natural Language Descriptions](https://vis.mit.edu/pubs/vis-text-model/) | Different semantic levels of chart description. |
| [Olli](https://umwelt-data.github.io/olli/using/) · [Chartability](https://chartability.github.io/POUR-CAF/) | Nonvisual exploration and data-task accessibility. |
| [Willett, Heer and Agrawala — Scented Widgets](https://idl.uw.edu/papers/scented-widgets) | Previewing data distribution within navigation controls. |
| [Observable Plot — Accessibility](https://observablehq.github.io/plot/features/accessibility) | Semantic descriptions within declarative charts. |
| [Ink & Switch — Potluck](https://www.inkandswitch.com/potluck/) | Gradually adding computation to editable source material. |

## Native interfaces

Apply through [Native](native.md). Start with the relevant platform rather than transferring web measurements directly.

| Source | Read for |
| --- | --- |
| [Apple — Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) | Platform foundations, patterns, inputs, components and technologies. |
| [Apple — Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles) · [Layout](https://developer.apple.com/design/human-interface-guidelines/layout) · [Typography](https://developer.apple.com/design/human-interface-guidelines/typography) | Native hierarchy, adaptation and reading. |
| [Apple — Sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars) · [Panels](https://developer.apple.com/design/human-interface-guidelines/panels) · [Modality](https://developer.apple.com/design/human-interface-guidelines/modality) | Presentation roles and task continuity. |
| [Apple — Focus and selection](https://developer.apple.com/design/human-interface-guidelines/focus-and-selection) · [Multitasking](https://developer.apple.com/design/human-interface-guidelines/multitasking) | Input ownership and retained work as context changes. |
| [Apple — Feedback](https://developer.apple.com/design/human-interface-guidelines/feedback) · [Loading](https://developer.apple.com/design/human-interface-guidelines/loading) · [Undo and redo](https://developer.apple.com/design/human-interface-guidelines/undo-and-redo) | Action response, waiting and recovery. |
| [SwiftUI — AnyLayout](https://developer.apple.com/documentation/SwiftUI/AnyLayout) | Changing layout while preserving stateful identity. |
| [Apple — Understanding and improving SwiftUI performance](https://developer.apple.com/documentation/xcode/understanding-and-improving-swiftui-performance) | Distinguishing expensive updates from excessive updates. |
| [Apple — Designing Fluid Interfaces](https://developer.apple.com/videos/play/wwdc2018/803/) | Continuous, interruptible feedback. |
| [Android — Canonical adaptive layouts](https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts) · [Compose list-detail](https://developer.android.com/develop/ui/compose/layouts/adaptive/list-detail) | Pane adaptation, navigation and object identity. |
| [Android — Insets](https://developer.android.com/develop/ui/compose/system/insets-ui) · [Back navigation](https://developer.android.com/guide/navigation/custom-back) | System-owned space and destination/history behavior. |

The [Apple HIG catalogue](https://developer.apple.com/design/human-interface-guidelines/) links current platform topics and their original guidance.

## AI-assisted design

Apply through [AI workflows](ai-workflows.md). Preference, visual similarity, code correctness and successful use are separate outcomes. A research system's findings do not automatically transfer to a prompt.

| Source | Read for |
| --- | --- |
| [Verbalized Sampling, v1](https://arxiv.org/html/2510.01171v1) · [George Nurijanian's shared post](https://x.com/nurijanian/status/2064318697431560232) | Bounded exploration for requested distinct directions or converging alternatives: jointly elicit candidates and response-likelihood estimates, then select through the task. Generated estimates are uncalibrated; reported diversity gains do not establish UI usability gains. The post is the discovery context, and the paper is the research source. |
| [birep — LLM UI smells, inspected revision](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb/3a763f1c06cd710e21c7d5966256ac6ac8809e2c) · [Author's HN context](https://news.ycombinator.com/item?id=50785228) · [Shared newsycombinator post](https://x.com/newsycombinator/status/2129609420149809417) | Practitioner prompts for reviewing contribution, repetition, truthful states and audience. Applied through [Design's contribution review](design.md#review-what-each-layer-contributes) and its specialist owners, without universal style bans or treating causal claims about models as established research. |
| [Contra Labs — Frontier Design Benchmark](https://contralabs.com/research/frontier-design-benchmark) | Real briefs/assets and distinct preference, execution and AI-resemblance questions. |
| [Contra Labs — Which AI model should build your website?](https://contralabs.com/research/which-ai-model-should-build-your-website) | Later results with a changed cohort; keep dated comparisons separate. |
| [Contra Labs — Design Crit](https://contralabs.com/research/design-crit) | Structured design judgement and its limits. |
| [Contra Labs — Human Creativity Benchmark](https://contralabs.com/research/human-creativity-benchmark) · [Dataset account](https://contralabs.com/research/human-creativity-benchmark-dataset) | Briefs and evaluation setup; the published totals need their own denominators. |
| [TASTE v3](https://arxiv.org/html/2605.20731v3) | Design-preference evaluation in the reported setting. |
| [Figma — Training a Figma-fluent editing model](https://www.figma.com/blog/training-a-figma-fluent-editing-model/) · [Code Connect in MCP](https://www.figma.com/blog/the-benefits-of-code-connect-in-mcp/) | Separating request fulfillment, structure and rendered faults; supplying real component context. |
| [SQUIRE](https://alan.leung.work/asset/paper/uist25.pdf) | Explicit edit boundaries and direct refinement within a constrained system. |
| [Misty v3](https://arxiv.org/html/2409.13900v3) | Source region, destination and transferable visual attributes. |
| [WidgetGen](https://arxiv.org/html/2608.12611v1) · [Designer-feedback research v2](https://arxiv.org/html/2509.16779v2) | Useful visual evidence and region-specific feedback. |
| [Figma2Code](https://arxiv.org/html/2604.13648v1) · [VF-Coder](https://arxiv.org/html/2604.19750v1) | Structural context and rendered feedback; bounded evaluation is not complete product behavior. |
| [FronTalk v3](https://arxiv.org/html/2601.04203v3) | Multi-turn refinement and forgotten requirements in simulated dialogues. |
| [MLLM as a UI Judge](https://arxiv.org/html/2510.08783v1) | Agreement with ratings versus ability to rank screens. |
| [Maru](https://arxiv.org/html/2608.25565v1) | Task-scoped information architecture and accumulated-context tradeoffs. |
| [Chen et al. — Generative Interfaces for Language Models](https://aclanthology.org/2026.findings-acl.74/) | Interface preference and evaluation choices in frontend-only experiments. |
| [Agentic Design Review System v2](https://arxiv.org/html/2508.10745v2) | Matching reference relationships within a specialised review system. |
| [Luke Wroblewski — Design Systems for AI Agents](https://www.lukew.com/ff/2164/design-systems-for-ai-agents) · [Design Feedback for AI Agents](https://origin.lukew.com/ff/2170/design-feedback-for-ai-agents) | Code-owned context and situated corrections. |
| [Luke Wroblewski — Design by Playground](https://origin.lukew.com/ff/2172/design-by-playground) | Temporary controls that answer a concrete design question. |
| [Apple — Generative AI](https://developer.apple.com/design/human-interface-guidelines/generative-ai) · [Machine learning](https://developer.apple.com/design/human-interface-guidelines/machine-learning) · [Agents in Xcode](https://developer.apple.com/videos/play/wwdc2026/227/) | User agency in AI features and agent-supported prototyping. |

## Source collections

Follow an author's relevant guide rather than importing the whole collection as additional instructions. These links replace copied reference trees; licenses are retained in [Third-party notices](../THIRD_PARTY_NOTICES.md).

| Source | Read for |
| --- | --- |
| [Emil Kowalski — Skills](https://github.com/emilkowalski/skills) | Animation vocabulary, controls and interface detail. |
| [Jakub Krehel — Skills](https://github.com/jakubkrehel/skills) · [Interfaces](https://interfaces.dev/) | Typography, writing, shared layouts and visual detail. Subscriber material has separate access. |
| [Paul Bakaus — Impeccable](https://github.com/pbakaus/impeccable) | Type, layout, visual direction and local corrections. |
| [Anthropic — Frontend Design](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/frontend-design/SKILL.md) | Subject-specific direction; fixed style bans remain source preferences. |
| [Damir Sokolovsky — Unslop](https://github.com/heydamir/unslop/tree/4652254daff586ff4739849395a127b56f7f8cc7/skills/unslop) | Removing unnecessary presentation while retaining meaning. |
| [Julien Thibeaut — UI Skills](https://github.com/ibelick/ui-skills) | Focused accessibility, motion and design-context guidance. |
| [Hairyf — Skills](https://github.com/hairyf/skills) | Motion references; prefer official installed-version documentation for API details. |
| [Cali Castle — Skills](https://github.com/CaliCastle/skills) | Signal Geometry and hierarchy. |
| [Google — Stitch Skills](https://github.com/google-labs-code/stitch-skills) | Design extraction and destination-specific context. |
| [Benji Taylor — Stageshow source](https://github.com/benjitaylor/skills/tree/802057409787133703c56001080169e347305572/stageshow) | Product illustration mechanisms; assets have [separate notices](https://github.com/benjitaylor/skills/blob/802057409787133703c56001080169e347305572/stageshow/NOTICE.md). |
| [Refero — Reference study](https://github.com/referodesign/refero_skill/blob/2382e518f90096df607196b9a635da2d1bc142f9/skills/refero-design/references/anti-ai-slop.md) · [Sri Sunchu — Reference digest](https://github.com/srikarsunchu/anti-slop-design/blob/de12efa60eaa41e61aef5ef3fa3f7de8a9470ddc/methods/digest-a-reference.md) | Explicit transferable relationships and reference context. |
| [Hallmark](https://github.com/Nutlope/hallmark) · [Taste](https://github.com/Leonxlnx/taste-skill) · [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Alternative direction and refinement methods; their defaults are optional. |
| [Ali Bey — Deft](https://usedeft.dev/topics) | Discovering original skills by topic and following attribution upstream. |

## Source context

Follow the public originals above for their current text, revisions and terms. These guides provide original summaries and adaptations, not copies of the linked articles, media or repositories. A citation is not a claim that every linked body or demonstration was read or executed. Match API guidance to the version in use.
