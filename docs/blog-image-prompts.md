# Blog image prompts

Prompts for generating blog post images that look like one series and match the site's colors
(see `src/styles/global.css`).

Every prompt is **fixed style block + one `[SUBJECT]` line**. Only the subject changes per post;
that is what keeps the images repeatable while each one stays unique.

## Palette

| Role                      | Name to use in prompts | Hex       | Source in the site             |
| ------------------------- | ---------------------- | --------- | ------------------------------ |
| Main color                | teal green             | `#13806b` | `--accent` (light)             |
| Bright highlight          | mint teal              | `#36baa2` | `--accent` (dark)              |
| Deep shade                | dark pine green        | `#005b4b` | Backstage header green         |
| Light background          | warm off-white         | `#fbfaf8` | `--bg` (light)                 |
| Soft tint                 | pale mint              | `#dff4ef` | `--accent-soft`                |
| Dark background           | near-black charcoal    | `#131316` | `--bg` (dark)                  |
| **Contrast color**        | warm amber             | `#f0b760` | `--status-preview` (dark)      |
| Contrast color, deep      | burnt amber            | `#a15c00` | `--status-preview` (light)     |
| Optional second contrast  | soft coral             | `#e8735a` | complement of the teal, new    |

Use amber for **one small detail only** (about 5–10 % of the image). It is the thing the eye lands on.

Image models treat hex codes as hints, so always write the color name *and* the hex.

## Format

- Blog hero and social card: **1200 × 630** (1.91:1). Generate at 16:9 and crop if the tool has no 1.91:1.
- Keep the subject in the middle 60 %, so that cropping and a title overlay don't cut it.
- No text in the image. Add titles in HTML or afterwards.

## House style: "Rehearsal room" (recommended)

Proberaum means rehearsal room, and the site mark is a test tube: a stage where experiments are tried out.

### Light version

```text
Flat vector editorial illustration, isometric view, of [SUBJECT].
The scene sits on a small rehearsal stage with a single spotlight cone from the top left.
Simple geometric shapes, thick rounded forms, subtle paper grain, soft long shadows, no outlines.
Strictly limited color palette: warm off-white background (#fbfaf8), teal green (#13806b) as
the main color, mint teal (#36baa2) for highlights, dark pine green (#005b4b) for shadows,
pale mint (#dff4ef) for large quiet areas.
Exactly one small detail in warm amber (#f0b760) as the focal point.
Lots of empty space, centered composition, calm and minimal, wide 16:9 format.
No text, no letters, no logos, no people's faces.
```

### Dark version

```text
Flat vector editorial illustration, isometric view, of [SUBJECT].
The scene sits on a small rehearsal stage in a dark room, lit by a single glowing spotlight
cone from the top left.
Simple geometric shapes, thick rounded forms, subtle grain, soft glow, no outlines.
Strictly limited color palette: near-black charcoal background (#131316), mint teal (#36baa2)
as the main color, light mint (#5fd4bd) for highlights, dark pine green (#0f3a31) for shadows.
Exactly one small detail in warm amber (#f0b760) as the focal point.
Lots of empty space, centered composition, calm and minimal, wide 16:9 format.
No text, no letters, no logos, no people's faces.
```

### Negative prompt (for tools that take one)

```text
text, letters, words, watermark, logo, signature, photorealistic, 3d render, gradient mesh,
purple, pink, blue, red, rainbow colors, clutter, busy background, faces, hands, UI screenshot
```

## Alternative styles

Pick one style for the whole blog and stay with it. These swap the first three lines of the house style;
keep the palette and the last three lines unchanged.

**Blueprint** (good for technical deep dives):

```text
Technical line drawing of [SUBJECT] in the style of an architectural blueprint.
Thin even lines, a faint dotted grid, small construction marks, flat and precise.
One part of the drawing is filled in solid, the rest is outline only.
```

**Paper cut** (good for announcements and release posts):

```text
Layered paper cut illustration of [SUBJECT], seen straight from the front.
Three to four stacked paper layers with soft drop shadows between them, like a small stage set.
Clean cut edges, matte paper texture, no outlines.
```

## Subject lines

Write the subject as one concrete object or small scene, not as an abstract idea.
A test tube, a spotlight, a stage curtain or a music stand may appear as a recurring prop.

| Post about                 | `[SUBJECT]`                                                                             |
| -------------------------- | --------------------------------------------------------------------------------------- |
| New plugin announcement    | a test tube standing on a small stage, a tiny plug floating inside the liquid           |
| GitHub Notifications       | an open mailbox on a stage with three paper envelopes flying out of it                  |
| Config viewer              | a large gear lying open like a book, with smaller gears visible inside                  |
| Env viewer                 | a row of labelled jars on a shelf, one jar glowing                                      |
| Icon viewer                | a wall of small square tiles, each with a simple geometric symbol, one tile pulled out  |
| Analytics → Browser Log    | a magnifying glass over a long paper tape with dots and dashes                          |
| Assets Catalog             | stacked moving boxes and a shelf with a cable, a lamp and a book, one box open          |
| Release / changelog        | a row of test tubes with rising fill levels, the last one bubbling over                 |
| Tutorial / how-to          | a music stand holding a sheet with simple step marks, a pencil next to it               |
| Roadmap / ideas            | an empty stage with tape marks on the floor and one spotlight                           |

## Let an LLM write the subject line

```text
You write subject lines for blog illustrations. Read the blog post below and answer with
exactly one line: a single concrete object or small scene (max. 20 words) that stands for the
post's main idea. Physical things only, no text, no logos, no brand marks, no people's faces.
It must work as a flat isometric illustration on a small rehearsal stage. Prefer props from
a rehearsal room or a lab (test tube, spotlight, curtain, music stand, cables, boxes).

Blog post:
<paste the post here>
```

## Keeping the series consistent

- **Never change the style block.** Change only `[SUBJECT]`.
- **Reuse the seed or a style reference** where the tool has one. Midjourney: add
  `--ar 16:9 --style raw --sref <URL of your first good image> --seed <n>`. Stable Diffusion / Flux: fix the
  seed and sampler. ChatGPT / Gemini: attach the first good image and write "same style and colors as this image".
- **Choose one reference image** from the first batch and use it as the style reference for all later posts.
- **Fix the colors afterwards** if they drift: reduce the image to the palette above (for example a gradient map
  in an image editor from `#005b4b` over `#13806b` to `#fbfaf8`, then paint the amber detail back in).
- Don't put the Backstage logo or other project logos into generated images.
