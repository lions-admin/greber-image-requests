# Image requests, batch 2: nine stills for the film and the "film continues" site

Same rules as batch 1 (`../README.md`): paste the **style block** first, attach the listed references from `refs/`,
generate at the highest resolution in the stated aspect ratio, save as PNG under the exact file name into
`assets/intro-gpt/output/`. All are illustrations and are labelled as such on the site.

Three of the references (`a12`, `a15`, `a16`) show a PAINTED cactus. They are attached only for shape, framing and
lighting. **The new images must show bare, unpainted pale basswood.**

## Check before accepting an image

- Bare pale wood only: no green, no white paint, no coloured pot.
- No text, no logo, no watermark.
- Background exactly as asked (pure black seamless for the film shots).
- The carving keeps its shape: one large upright paddle-shaped pad, one smaller oval pad on its upper left shoulder,
  a five-petal flower on top tilted slightly forward, a short round tapered pot with a thick rim.

## Style block (start of every prompt)

```
Still frame from a high-end cinematic product launch film. Photorealistic, large-format cinema camera, macro prime, very shallow depth of field, fine natural film grain. Restrained palette: black, cream and the natural colour of pale basswood. One soft warm key light from the right, a thin cool rim light on the opposite edge. Precise, serious, premium. No paint, no bright colours, no toys, no text, no logos, no watermark, no borders.
```

## 1. `e01-film-flower-natural.png`: the film's climax

- Aspect 16:9 (3840 × 2160)
- References: `refs/a12-flower-macro.jpg` (framing), `refs/c04-stage4.jpg` (the unpainted flower)

```
Macro close-up of a hand-carved five-petal flower in bare pale basswood, the top of a small carved cactus, on a pure black seamless background. Same framing as the first attached image, but UNPAINTED like the second attached image: crisp knife facets on every petal, a small faceted centre, fine wood fibres visible, a few specks of wood dust. The flower fills the centre of the frame; the edges fall to pure black. Landscape 16:9.
```

## 2. `e02-film-finished-natural.png`: the finished piece, film and site

- Aspect 16:9 (3840 × 2160)
- References: `refs/a15-finished-three-quarter.jpg` (framing and light), `refs/c05-stage5.jpg`, `refs/c07-closing-natural.jpg` (the unpainted piece)

```
The finished hand-carved cactus, about 9 cm tall, in bare pale basswood sanded smooth, standing centred on a pure black seamless surface with a faint reflection under it, three-quarter view. Same framing and lighting as the first attached image, but UNPAINTED like the other attached images: one large upright paddle-shaped pad, one smaller oval pad on its upper left shoulder, a five-petal flower on top tilted slightly forward, a short round tapered pot with a thick rim, small shallow dots carved into the pads. Pure black around it. Landscape 16:9.
```

## 3. `e03-film-finished-portrait.png`: the same shot for phones

- Aspect 9:16 (2160 × 3840)
- Reference: the image produced by prompt 2

```
The same object, same light and same pure black seamless background as the attached frame, recomposed as a vertical 9:16 image: the carving stands centred, filling about half of the frame height, with black space above and below it. Portrait 9:16.
```

## 4. `e04-macro-blade.png`: porthole close-up, the knife

- Aspect 1:1 (2048 × 2048)
- References: `refs/a07-knife-edge.jpg`, `refs/c06-hands.jpg`

```
Extreme macro, square frame, subject centred: the snapped-segment steel blade of a slim 9 mm utility knife slicing into pale basswood, a thin translucent curl of shaving rising from the edge and glowing in the light. Dark background. The subject sits inside the central circle of the frame; the corners can fall to black. Square 1:1.
```

## 5. `e05-macro-glove.png`: porthole close-up, the glove

- Aspect 1:1 (2048 × 2048)
- Reference: `refs/c06-hands.jpg`

```
Extreme macro, square frame, subject centred: the fingers of a light grey cut-resistant knit glove gripping a slim square block of pale basswood, the weave of the knit and the wood fibres both sharp. Dark background. The subject sits inside the central circle of the frame; the corners can fall to black. Square 1:1.
```

## 6. `e06-macro-facets.png`: porthole close-up, the wood

- Aspect 1:1 (2048 × 2048)
- Reference: `refs/c04-stage4.jpg`

```
Extreme macro, square frame: the surface of a hand-carved piece of pale basswood, a field of crisp overlapping knife facets with raking light across them, fine fibres and a little wood dust in the hollows. No recognisable object, only the carved surface. Corners fall to shadow. Square 1:1.
```

## 7. `e07-macro-leather.png`: porthole close-up, the case

- Aspect 1:1 (2048 × 2048)
- Reference: `refs/c08-kit-bench.jpg`

```
Extreme macro, square frame, subject centred: the corner of a cognac vegetable-tanned leather tool case, its brass-coloured zip teeth and puller and a line of even stitching, natural grain of the leather sharp. No embossing, no text. Dark background; the corners can fall to black. Square 1:1.
```

## 8. `e08-order-natural.png`: the order and closing shot

- Aspect 16:9 (3840 × 2160)
- References: `refs/c07-closing-natural.jpg`, `refs/c05-stage5.jpg`

```
The finished hand-carved cactus in bare pale basswood (same object as the attached images) standing in the RIGHT third of the frame on a pure black seamless surface, lit dramatically from the right side so half of it falls into shadow, a thin cool rim light tracing its left edge, a faint reflection under it. The LEFT two thirds are pure, empty black: space for one sentence and one button. Landscape 16:9.
```

## 9. `e09-film-kit-natural.png`: the kit with the finished piece, film

- Aspect 16:9 (3840 × 2160)
- References: `refs/a16-kit-and-cactus.jpg` (framing), `refs/c08-kit-bench.jpg`, `refs/c05-stage5.jpg`

```
On a pure black seamless surface, same framing and light as the first attached image: the closed cognac leather tool case (no embossing, no text), three slim square pale basswood sticks, a pencil, a short steel ruler and a slim 9 mm utility knife, neatly arranged, and beside them the finished cactus in BARE, UNPAINTED pale basswood as in the other attached images. Everything sharp, centred, with black space around the group. Landscape 16:9.
```

## References in `refs/`

| File | What it is |
|---|---|
| `a12-flower-macro.jpg`, `a15-finished-three-quarter.jpg`, `a16-kit-and-cactus.jpg` | Current film shots with the PAINTED cactus: framing and light only |
| `a07-knife-edge.jpg` | Current knife macro |
| `c04-stage4.jpg`, `c05-stage5.jpg`, `c07-closing-natural.jpg` | The unpainted carving: this is how the wood must look |
| `c06-hands.jpg` | Hands, glove and knife |
| `c08-kit-bench.jpg` | The leather case and tools |
