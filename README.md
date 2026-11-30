# Image requests: seven stills for the storefront

Seven studio stills the site still needs. Each one has a prompt below and the reference images to attach from
`refs/`. They are illustrations: the site labels every one of them "Illustration".

## How to deliver

- Generate each image at the highest resolution the tool offers, in the aspect ratio stated.
- Save as PNG under the exact file name given, into `assets/intro-gpt/output/`.
- Paste the **style block** at the start of every prompt.
- Attach the listed references; they keep the same bench and the same light across all stills.

## Check before accepting an image

- No painted cactus and no bright colours (no green, no white flower).
- No text anywhere in the picture: no label text, no brand on the case, no watermark.
- The dark, empty area is where the prompt asks for it. The headline sits there.

## Style block (start of every prompt)

```
Still frame from a high-end cinematic craft film, the kind made for luxury knife and furniture makers. Photorealistic, large-format cinema camera, 100 mm macro prime, very shallow depth of field, fine natural film grain. Worn dark walnut workbench, deep near-black workshop background with soft warm bokeh, one warm low key light from the right raking across the wood so every fibre and facet shows, a thin cool rim light. Rich, restrained, adult. No toys, no bright colours, no paint, no text, no logos, no watermark, no borders.
```

## 1. `d01-hero-wide.png`: home hero, desktop

- Aspect 16:9 (3840 × 2160)
- References: `refs/c06-hands.jpg`, `refs/c01-hero-bench.jpg`

```
Extreme close-up of a wood carver at work, placed in the RIGHT third of the frame. A left hand in a light grey cut-resistant knit glove holds a slim pale basswood piece that is half way from a square block to a rounded organic form, with crisp knife facets catching the light. The bare right hand draws a slim 9 mm snap-off utility knife through the wood, and one long translucent curl of shaving lifts off the blade, backlit and glowing. Fine dust hangs in the light. Only hands and forearms, dark sleeves, no face. The LEFT two thirds of the frame fall into deep soft shadow over the dark bench with a few faint shavings: clean, almost empty negative space for a large headline. Landscape 16:9.
```

## 2. `d02-hero-portrait.png`: home hero, phone

- Aspect 9:16 (2160 × 3840)
- Reference: the image produced by prompt 1

```
The same scene, same hands, same light as the attached frame, recomposed as a vertical 9:16 image. The hands, knife, block and glowing curl of shaving sit in the UPPER HALF of the frame, centred, with a little dark space above them. The edge of the walnut bench runs just below the hands. The entire LOWER HALF of the frame is deep, even, near-black shadow (colour close to #110c09) with no objects and no detail: clean space for a headline and buttons. Portrait 9:16.
```

## 3. `d03-stage3.png`: stage 3, "rounded pads"

- Aspect 4:5 (2048 × 2560)
- References: `refs/c04-stage4.jpg`, `refs/c05-stage5.jpg`

```
A small unfinished basswood carving, about 9 cm tall, standing on the bench, centred, seen at three-quarter view. It is the same object as in the attached frames at an EARLIER stage: the round tapered pot with a thick rim, the large upright paddle-shaped pad and the smaller oval pad on its upper left shoulder are already rounded into soft volumes with visible knife facets. The flower is NOT carved yet: where it will be, the top of the piece is still a small rough faceted knob of uncut wood that grows out of the pad as one piece (not a separate cube placed on top). Bare pale basswood, no paint. Fresh shavings around its foot. Portrait 4:5.
```

## 4. `d04-delivery.png`: delivery page head

- Aspect 16:9 (3840 × 2160)
- Reference: `refs/c08-kit-bench.jpg`

```
No people. In the RIGHT half of the frame, on the workbench: a small plain kraft cardboard shipping box, closed and sealed with paper tape, with a blank white shipping label (no text, no barcode), tied once with natural twine. Beside it the closed cognac leather tool case from the attached frame, and a few pale wood shavings. The LEFT half falls into deep soft shadow: clean negative space for a headline. Landscape 16:9.
```

## 5. `d05-about-sketch.png`: About page head

- Aspect 16:9 (3840 × 2160)
- References: `refs/c01-hero-bench.jpg`, `refs/pencil-outline-photo.jpg`

```
No people. In the RIGHT half of the frame, on the workbench: an open sketchbook with cream paper showing two light graphite construction drawings of the same simple plant form, a front view and a side view, with faint horizontal guide lines joining them. Beside it a slim square block of pale basswood with the same outline pencilled on its face, a pencil and a short steel ruler. The LEFT half falls into deep soft shadow: clean negative space for a headline. Landscape 16:9.
```

## 6. `d06-bench-portrait.png`: page-head backdrop, phone

- Aspect 4:5 (2048 × 2560)
- Reference: `refs/c09-bench-wide.jpg`

```
No people, no object in the centre. The same empty carver's bench as the attached frame, recomposed vertically: the dark walnut surface with a low drift of pale curled shavings and one pencil sits in the UPPER third of the frame, lit by a shaft of warm light with fine dust; soft shelves with wooden blocks far out of focus behind it. The LOWER two thirds fade into deep, even, near-black shadow for text. Portrait 4:5.
```

## 7. `d07-lesson-poster.png`: sample-lesson player poster

- Aspect 16:9 (3840 × 2160)
- Reference: `refs/c06-hands.jpg`

```
Over-the-shoulder view down onto the workbench, as a student would see a teacher's hands: a gloved left hand steadies a slim pale basswood block with a light pencil outline on its face, the bare right hand holds a slim utility knife just above it, about to make the first cut. Tools laid out neatly at the edge of the frame: pencil, steel ruler. The composition is centred and calm, with a darker, emptier area in the middle-lower part of the frame where a play button will sit. Landscape 16:9.
```

## References in `refs/`

| File | What it is |
|---|---|
| `c06-hands.jpg` | Current hero still: gloved hand, knife, curl of shaving |
| `c01-hero-bench.jpg` | The bench set and its light |
| `c04-stage4.jpg`, `c05-stage5.jpg` | The carving at stages 4 and 5 (shape reference for stage 3) |
| `c08-kit-bench.jpg` | The leather case on the bench |
| `c09-bench-wide.jpg` | The empty bench |
| `pencil-outline-photo.jpg` | Real photo of the pencil outline on the block |

All but the last are generated illustrations, downsized from `assets/intro-gpt/output/`.

## Batch 2

Nine more stills (film shots in natural wood, porthole close-ups, the order shot): see `batch-2/README.md`.
