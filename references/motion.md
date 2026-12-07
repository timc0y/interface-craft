# Motion and continuity

Use motion to explain response, identity or change, including deliberate brand
expression where it serves the experience. Choose its amount from the
interaction's frequency, the product's character and the person's preferences.

[Anchors](#choose-what-stays-stable) · [Gestures](#make-direct-manipulation-continuous) ·
[Geometry](#keep-geometry-honest) · [Interruption](#respect-repetition-and-interruption) ·
[Access](#keep-access-independent-of-animation) · [Implementation](#keep-implementation-proportional)

## Choose what stays stable

Before choosing an effect, name the object, trigger, destination and anchor.
Selection, focus, hover, activation and saved state remain separate meanings.
A moving highlight does not supply keyboard navigation or authorize a gap click.

An animated status must represent a real condition or operation. A pulsing dot
does not establish that data is live, and a decorative sequence must not imply
measured progress. Define the [actual state](content.md#write-the-actual-state)
and its end or failure condition before choosing its feedback. Keep brand
animation recognizable as expression rather than telemetry.

| Change | Useful relationship |
| --- | --- |
| Content enters or leaves | Coordinate its occupied space and content; include an icon's gap in its footprint. |
| An object moves between views | Preserve its identity through the handoff, separately from unrelated arrivals. |
| A label changes | Anchor the control edge, baseline or visible group; keep text unstretched. |
| A panel expands | Let its geometry carry attached content and neighbors. |
| Input reverses an unfinished transition | Continue from the visible position, with the same meaningful relationships. |

Give a sequence one owner and express dependent beats relative to one another.
Independent timers for a frame, its text and its neighbors can create seams even
when the endpoints agree. [Rauno's interaction-design essay](https://rauno.me/craft/interaction-design)
and [Stageshow's relationship examples](https://github.com/benjitaylor/skills/blob/802057409787133703c56001080169e347305572/stageshow/teaching/relationships.tsx)
explain these mechanisms.

## Make direct manipulation continuous

Preserve the grab point during drag and allow the platform's recognizer to own
direction, scrolling and cancellation. If someone grabs a settling object,
start from its current visible position rather than its previous target.

Choose release outcomes using relevant position and recent velocity. A whole-drag
average can point the wrong way after a late reversal. Project the likely endpoint
to choose an allowed snap or dismissal, then pass the appropriate initial velocity
to the settlement. Destination choice and spring velocity are separate inputs.
[Apple's fluid-interface talk](https://developer.apple.com/videos/play/wwdc2018/803/)
explains the handoff; its distances and deceleration examples are platform-specific.

Keep units compatible. A CSS-pixel velocity per millisecond differs by a factor
of 1,000 from pixels per second. A damping ratio is not a damping-force parameter.
In [Motion's transitions](https://motion.dev/docs/react-transitions), physics
springs using stiffness, damping and mass incorporate velocity; duration/bounce
springs serve a different contract. Use the installed primitive's behavior where
it already fits.

Retain keyboard or non-drag alternatives through [interaction](interaction.md).
Acknowledging a gesture does not mean its operation has been saved.

## Keep geometry honest

Retarget one decorative indicator while the person moves between stable options.
On fresh entry, start at the current destination or a deliberate selected origin,
not stale previous-session coordinates. When filtering, fonts or content move
the destination underneath it, remeasure and settle the geometry without falsely
suggesting another choice. A row-ID list alone cannot detect every resize.

Let a nested disclosure own the height change it initiates; an already-open
ancestor can follow without a second spring chasing each frame. Keep a search
field anchored while its result panel changes size, allowing the far edge to
move. [Fluid Functionalism](https://www.fluidfunctionalism.com/docs/) provides
examples; the existing control retains selection, focus and activation ownership.

For shallow press feedback, moving only the decorative face can leave label,
focus and hit target stable. Scaling a whole wide button produces more travel
than scaling a narrow one by the same fraction. Choose the material relationship
instead of copying a universal scale or spring value.

## Respect repetition and interruption

Begin acknowledgement promptly without delaying the action. Frequent typing,
hover and repeated controls generally need less travel than an occasional
sheet. A first-use sequence can become distracting on every return.
[Emil Kowalski's practical animation tips](https://emilkowal.ski/ui/7-practical-animation-tips)
and [Rauno's discussion of novelty](https://rauno.me/craft/novelty) supply examples,
not universal timing budgets.

For tooltip groups, distinguish initial discovery from warm traversal between
neighbors. Use the primitive's shared delay owner; separate providers can lose
that interaction memory. Preserve focus access, dismissal and the real accessible
name. [Radix's tooltip contract](https://www.radix-ui.com/primitives/docs/components/tooltip)
documents one implementation.

For streaming content, preserve the reader's place and do not replay entrances
on loaded history. For an illustrated sequence, keep a readable settled result
and explicit replay where useful. [Interaction](interaction.md) owns live
transcript behavior; [design](design.md#compose-product-media) owns product stories.

## Keep access independent of animation

Honor reduced-motion preferences with less spatial motion or no animation while
retaining the state change. Keep settled content available when animation is
disabled, interrupted or unavailable. Inspect CSS keyframes and direct layout
animations as well as a library's global provider.

Synchronize visibility, pointer handling and keyboard access with real open or
closed state. Opening a disclosure must expose its contents before the next Tab;
a delayed visibility transition can skip them. An invisible closed panel must
not retain focusable controls.

Necessary focus movement, cleanup and unmounting must not depend solely on an
animation finishing. [`transitionend`](https://developer.mozilla.org/en-US/docs/Web/API/Element/transitionend_event)
does not fire when duration and delay are zero, and cancellation can prevent it.
Cancel stale exits so they cannot remove a reopened surface. Removing animation
also means removing obsolete timers, hidden initial states and callback dependencies.

Automatic moving or updating content can require independent pause, stop or hide
controls under [WCAG's conditions](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html).
Reduced motion does not replace those controls; use [accessibility](accessibility.md)
for the applicable requirements.

## Keep implementation proportional

Use the current library and browser behavior for the actual interaction.
Transform and opacity animations are useful options, but property names alone
do not establish compositor-only execution. Repeated layout reads/writes,
repainting large layers and unnecessary promotion can each cause slowdowns.
[Motion's performance guide](https://motion.dev/docs/performance) describes current
capabilities; match them to the installed version.

For timeline libraries, one parent timeline should own a coordinated sequence.
Do not give children competing scroll controllers. Scope listeners, timers and
animations to the component and remove them together.
[GSAP's ScrollTrigger guidance](https://gsap.com/resources/st-mistakes/)
explains these ownership boundaries.
