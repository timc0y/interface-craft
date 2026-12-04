# Typography, color and optical detail

Establish roles before values. Refine the actual font, content, surface and
display size together, using existing system owners where they fit.

[Roles](#give-type-a-job) · [Wrapping](#tune-measure-and-wrapping) ·
[Font delivery](#use-the-intended-font) · [Color](#give-color-a-role) ·
[Optical detail](#finish-small-details)

## Give type a job

Map titles, answers, explanations, labels, actions, values and conditions to
distinct reading jobs. Use semantic headings for the document outline; a large
metric is not automatically a heading. Visual hierarchy depends on position,
measure, weight, contrast and spacing together.

Set real headings, sentences, controls and numbers in candidate faces. Tune
size, line height, weight and width as a relationship before deriving reusable
roles. A face that works in a display title may fail in a dense filter.
[Tim Brown's flexible typesetting](https://alistapart.com/article/flexible-typesetting/)
explains these dependencies.

Important conditions may look secondary while remaining decisive. Give them
readable size and contrast on the actual background. If action labels overwhelm
an answer, reduce their emphasis before enlarging everything else. Generous hit
targets do not require equally large labels.

When consolidating styles, map equivalent jobs to existing roles. Keep useful
differences between editorial text, controls and numerical data. Fewer styles
alone do not establish better typography.

## Tune measure and wrapping

Give important text space before shrinking it. A prose width near `65ch` is a
starting experiment, not a universal limit: `ch` measures the zero glyph, and
actual line length depends on the content and face. Captions, controls and
tables need their own widths. Let wrapping containers grow.

Choose wrapping for the intended footprint. `text-wrap: balance` equalizes line
lengths; `pretty` can improve endings while keeping a fuller measure. Either can
suit a heading, and browser algorithms differ.
[WebKit's comparison](https://webkit.org/blog/16547/better-typography-with-text-wrap-pretty/)
shows the distinction. Avoid fixed line breaks chosen for one screenshot.

Keep headings close to their content and larger gaps between meaningful groups.
Allow names and translations to wrap. Where truncation serves scanning, provide
a reachable full value on keyboard and touch. Preserve language and direction
with suitable `lang`, logical properties and isolated mixed-direction values.

For fluid type, map needed roles rather than applying independent ramps
everywhere. Inspect their relative hierarchy through intermediate widths and
respect root-size preferences. [Utopia](https://utopia.fyi/type/calculator/)
provides a method; its author's
[zoom caveats](https://www.trysmudford.com/blog/utopia-wcag-warnings/)
explain why `clamp()` alone does not establish adequate enlargement.

## Use the intended font

Inspect actual rendered faces, weights and script coverage. A declared family
can fall back; `document.fonts.ready` means loading has settled, not that every
glyph uses the intended face. Even
[`document.fonts.check()`](https://developer.mozilla.org/en-US/docs/Web/API/FontFaceSet/check)
can report true for an absent family. Repair the existing loader rather than
silently changing the identity.

Load the weights, styles and languages needed. Choose `font-display` according
to reading and brand needs, and inspect late discovery before adding preload.
[web.dev's font guidance](https://web.dev/articles/font-best-practices)
explains the tradeoffs; variable fonts are not inherently smaller.

Use semantic font properties before low-level feature tags. A supported grade
axis can alter stroke treatment without changing spacing, but that is
face-specific. Custom `font-variation-settings` lists replace one another in the
cascade; consolidate independently changing axes in one declaration. Weight and
optical size can change together, so the heaviest state is not necessarily the
widest. [CSS Fonts](https://www.w3.org/TR/css-fonts-4/#font-variation-settings-def)
defines the underlying behavior.

Compare real identifiers, diacritics, currencies and relevant scripts at their
working sizes. A Latin alphabet specimen cannot establish another script's fit.
Keep browser flow for ordinary text; use custom measurement only for a layout
that needs it, with the same font and wrapping contract as the eventual render.

## Give color a role

Define surfaces, text levels, boundaries, actions, selection and status. Keep
recurring meanings consistent and available without hue alone. Judge a surface
against its immediate parent, including nested cards and overlays.

Evaluate actual foreground/background pairs through transparency, images and
themes. Equal OKLCH lightness differences do not establish equal contrast.
Inspect gamut and displayed colors; inspect gradient interpolation as well as
its endpoints. [CSS Color](https://www.w3.org/TR/css-color-4/) defines the color
spaces, and [accessibility](accessibility.md) owns applicable contrast criteria.

Use borders, fill and elevation for meaningful separation. Increasing shadow
blur can make a dark surface less distinct. For depth, separate a crisp contact
edge from a faint wider shadow and keep the light direction coherent.
[Josh Comeau's shadow guide](https://www.joshwcomeau.com/css/designing-shadows/)
and [Rauno's depth studies](https://rauno.me/craft/depth) provide useful models.

## Finish small details

| Detail | Useful treatment |
| --- | --- |
| Numerical comparisons and counters | Use supported tabular digits and locale formatting; reserve changing digit counts separately. Keep units, periods and missing-value meaning. |
| Icon and label alignment | Compare visible glyphs with the loaded face; fix their shared owner rather than adding scattered caller offsets. |
| Changing action labels | Choose a stable edge or group; reserve the largest supported footprint or resize deliberately. Hidden measuring copies must not add accessible text. |
| Close nested corners | Outer radius minus inset is a geometric starting point for equal insets, not a rule for independent surfaces. |
| Light media on a light surface | Give the image one purposeful edge where needed; retain intentionally borderless art and logos. |
| Clipped images or animated labels | Keep focus outside local clipping and settled glyphs inside the clear region. Decorative overlays should not intercept input. |

Choose crops by meaning: preserve the whole work when its boundary matters, or
bring a detail closer when scale reveals it. Reserve the presentation frame
without inventing source dimensions. Keep source artwork and text crisp instead
of using blur, masks or decorative depth to conceal unresolved layout.
