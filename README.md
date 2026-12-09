# 🍌 Awesome Nano Banana 3 Prompts

> 🎨 A curated collection of creative prompts for Google's Nano Banana 3 image model.

Maintained by **[Borealbit](https://borealbit.com)**.

---

## 🌐 Try It Online

- 🏢 **[Borealbit](https://borealbit.com)** — independent software studio making apps for iPhone and iPad.
- 🖼️ **[AskGlyph](https://askglyph.com)** — AI image creation: create product and brand visuals from a brief or reference, then refine in the same creation.

---

## 🏛️ Official Google Examples

> Prompts and example images published by Google for **Nano Banana 3**, collected from Google DeepMind, the Google Cloud Blog, the Gemini API docs, and the official Gemini cookbook. Prompt text is copied from the official source; each entry links back to its source page and section.

### Contents

- **[Google DeepMind — Nano Banana 3 model page](#deepmind)** — 7 entries (7 with official images)
- **[Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](#cloud-prompting-guide)** — 15 entries (14 with official images)
- **[Google Cloud Blog — Developer's guide to Nano Banana 3](#cloud-developers-guide)** — 9 entries (9 with official images)

**Total: 31 official entries.**

| # | Example | Capability | Official image |
| --- | --- | --- | :---: |
| [G-01](#g-01-pencil-in-a-glass-of-water-snells-law-refraction) | Pencil in a glass of water (Snell’s law refraction) | Capabilities (real-world knowledge) | ✅ |
| [G-02](#g-02-soap-drop-and-pepper-marangoni-effect) | Soap drop and pepper (Marangoni effect) | Capabilities (real-world knowledge) | ✅ |
| [G-03](#g-03-leaf-stomata-fluorescence-micrograph) | Leaf stomata (fluorescence micrograph) | Capabilities (real-world knowledge) | ✅ |
| [G-04](#g-04-red-onion-cells-in-plasmolysis-brightfield-micrograph) | Red onion cells in plasmolysis (brightfield micrograph) | Capabilities (real-world knowledge) | ✅ |
| [G-05](#g-05-pamukkale-terraces-as-layered-cut-paper-relief) | Pamukkale terraces as layered cut-paper relief | Capabilities (real-world knowledge) | ✅ |
| [G-06](#g-06-casa-do-penedo-in-watercolor-and-ink) | Casa do Penedo in watercolor and ink | Capabilities (real-world knowledge) | ✅ |
| [G-07](#g-07-socotra-dragons-blood-tree) | Socotra dragon’s blood tree | Capabilities (real-world knowledge) | ✅ |
| [G-08](#g-08-prompt-edit-reupholster-a-cobalt-sofa-in-terracotta-bouclé) | Prompt edit: reupholster a cobalt sofa in terracotta bouclé | Precise edits | ✅ |
| [G-09](#g-09-sketch-annotation-move-a-lounge-chair-and-swap-a-cube-for-a-floor-lamp) | Sketch annotation: move a lounge chair and swap a cube for a floor lamp | Precise edits | ✅ |
| [G-10](#g-10-mask-edit-replace-masked-jeans-with-a-pleated-midi-skirt) | Mask edit: replace masked jeans with a pleated midi skirt | Precise edits | ✅ |
| [G-11](#g-11-in-place-extraction-apparel-cutouts-from-a-street-style-shot) | In-place extraction: apparel cutouts from a street-style shot | Transparent images and cutouts | ✅ |
| [G-12](#g-12-die-cut-sticker-9999-uptime-cloud-badge) | Die-cut sticker: “99.99% UPTIME” cloud badge | Transparent images and cutouts | ✅ |
| [G-13](#g-13-motion-poster-decomposed-into-4-aligned-layers) | MOTION poster decomposed into 4 aligned layers | Layer decomposition | ✅ |
| [G-14](#g-14-adventure-game-key-art-decomposed-into-4-parallax-depth-layers) | Adventure-game key art decomposed into 4 parallax depth layers | Layer decomposition | ✅ |
| [G-15](#g-15-new-layered-ad-in-your-own-world-headphone-campaign) | New layered ad: “In your own world.” headphone campaign | Layered SVG with editable text | ✅ |
| [G-16](#g-16-convert-an-existing-slide-into-a-layered-svg) | Convert an existing slide into a layered SVG | Layered SVG with editable text | ✅ |
| [G-17](#g-17-wrap-a-flat-label-onto-a-blank-can-hex-ink-and-text) | Wrap a flat label onto a blank can (HEX ink and text) | Brand control (HEX colors, packaging) | ✅ |
| [G-18](#g-18-branch-hex-flavor-variants-and-a-squeezed-can) | Branch HEX flavor variants and a squeezed can | Brand control (HEX colors, packaging) | ✅ |
| [G-19](#g-19-reference-font-matching-next-and-rise-headline) | Reference font matching: “NEXT” and “RISE” headline | Brand control (fonts) | ✅ |
| [G-20](#g-20-localize-a-cloud-platform-slide-into-spanish) | Localize a cloud platform slide into Spanish | Localization | ✅ |
| [G-21](#g-21-search-grounded-bean-to-bar-process-slide) | Search-grounded “BEAN TO BAR” process slide | 8K and real-world grounding | ✅ |
| [G-22](#g-22-summarize-a-pdf-into-an-executive-slide) | Summarize a PDF into an executive slide | 8K and real-world grounding | — |
| [G-23](#g-23-rain-slicked-street-photo-with-style-bubble-lettering) | Rain-slicked street photo with “STYLE” bubble lettering | Image generation | ✅ |
| [G-24](#g-24-die-cut-sticker-of-a-rocket-launching-transparent-background) | Die-cut sticker of a rocket launching (transparent background) | Transparent backgrounds | ✅ |
| [G-25](#g-25-search-grounded-typographic-flyer-for-google-cloud-next-2027) | Search-grounded typographic flyer for Google Cloud Next 2027 | Tool use (web + image search) | ✅ |
| [G-26](#g-26-search-query-graphic-from-a-youtube-video) | Search-query graphic from a YouTube video | Video-to-image | ✅ |
| [G-27](#g-27-multi-reference-outfit-on-cardstock-with-a-giant-paperclip) | Multi-reference outfit on cardstock with a giant paperclip | Multi-reference | ✅ |
| [G-28](#g-28-seattle-sasquatch-logo-two-turn-chat-edit) | Seattle Sasquatch logo, two-turn chat edit | Chat-based iterative editing | ✅ |
| [G-29](#g-29-mask-edit-royal-blue-leather-stripes-with-emerald-centers) | Mask edit: royal blue leather stripes with emerald centers | Mask-based editing | ✅ |
| [G-30](#g-30-decompose-the-layers-in-an-apartment-room-image) | Decompose the layers in an apartment-room image | Layer decomposition | ✅ |
| [G-31](#g-31-vibe-magazine-winter-cover-as-an-editable-layered-svg) | VIBE magazine winter cover as an editable layered SVG | Editable layered SVG | ✅ |

<a id="deepmind"></a>

### 📍 Google DeepMind — Nano Banana 3 model page

Source: [https://deepmind.google/models/nano-banana/nano-banana-3/](https://deepmind.google/models/nano-banana/nano-banana-3/)

The Capabilities carousel shows 8 slides, but slide 2 (iron filings around a bar magnet) repeats the prompt of slide 1, so it is not listed separately.

### G-01: Pencil in a glass of water (Snell’s law refraction)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
16:9 widescreen crisp 0-degree tabletop-level optical-physics photograph captured on an 85mm medium-format lens in blazing bright sunlit morning kitchen light, turning the simplest high-school Snell's Law refraction demo—a yellow pencil resting in a clear glass of water—into dazzling museum-grade crystal optics. Follow this exact spatial layout: anchored crisply off-center left across x=18-50%, y=10-86% stands a tall cylindrical crystal-clear smooth thin-walled borosilicate drinking glass resting flush on a bright sunlit snow-white woven linen tabletop (y=72-100%) against a luminous airy pale sky-white sunlit plaster backdrop (y=0-74%). Filled cleanly to mid-height at y=46% with crystal-clear water topped by a gleaming silver-bright concave surface meniscus and tiny sparkling micro-bubbles clinging along the inner glass wall, the glass holds one bright classic hexagonal canary-yellow wooden pencil with pink rubber eraser and sharpened graphite tip leaning diagonally from upper-left (x=14%, y=6%) down into lower-right inside the glass (x=44%, y=80%)! Right across the gleaming water boundary at y=46%, authentic Snell's Law optical refraction visibly snaps and shifts the submerged lower half of the yellow pencil starkly sideways and magnifies its width cleanly inside the curved cylindrical water lens! Projected dynamically across the entire bright open right half of the white linen cloth (x=48-100%, y=64-98%), sunlight focused through the cylindrical water glass paints a dazzling crisp bright optical caustic—twin blazing pearlescent-white curving light arcs fringed softly with subtle prismatic cyan and warm amber spectral dispersion edges! Direct blazing morning sunlight from upper-left at 10 o'clock illuminates the crystal glass, bright yellow wood grain, and luminous caustic wings with radiant high-key clarity. Overall contrast is crisp, luminous everyday optical elegance.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g01-deepmind.jpg" width="700" alt="Official Google example image (G-01)">
</div>

<sub>Image: A yellow pencil in a glass of water, demonstrating light refraction.</sub>

#### 📌 Details

- **Source:** [Google DeepMind — Nano Banana 3](https://deepmind.google/models/nano-banana/nano-banana-3/) · Capabilities carousel, slide 1
- **Capability:** Capabilities (real-world knowledge)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-02: Soap drop and pepper (Marangoni effect)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
16:9 widescreen direct 90-degree overhead high-speed kitchen-physics macro photograph captured at 1/2000 second on an 85mm macro lens at f/4.5 in bright sunlit morning daylight, capturing the classic Marangoni surface-tension recoil the instant a single drop of golden dish soap touches pepper-dusted water in a white porcelain dish. Follow this exact spatial layout: centered slightly left across x=16-84%, y=4-94% on a sunlit pale blonde butcher-block tabletop sits a wide, shallow, minimalist matte-white ceramic dish filled with crystal-clear water. Right at the center of the water surface (x=48%, y=48%), a sleek clear glass pipette tip just above frame has released one tiny luminous golden-amber drop of liquid surfactant touching the water—creating a tiny concentric ripple ring and an instant radial surface-tension gradient! Swept outward in a dramatic, razor-sharp circular recoil front from x=30-66%, y=22-74% is a completely pristine, crystal-clear circular central zone of pure bare water surrounded by a dense, crisp, radially streaking halo ring of thousands of floating dark finely ground black-and-reddish peppercorn flakes crowded toward the outer porcelain rim! Bright morning sunlight casts tiny sharp shadows of the floating pepper ring directly onto the submerged white porcelain floor a centimeter below. Zero hands, zero text, full-bleed photograph, no borders. Overall contrast is joyful, unmistakable everyday fluid-surface physics.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g02-deepmind.jpg" width="700" alt="Official Google example image (G-02)">
</div>

<sub>Image: A top-down view of a glass dropper releasing a yellow drop into a bowl of water, dispersin</sub>

#### 📌 Details

- **Source:** [Google DeepMind — Nano Banana 3](https://deepmind.google/models/nano-banana/nano-banana-3/) · Capabilities carousel, slide 3
- **Capability:** Capabilities (real-world knowledge)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-03: Leaf stomata (fluorescence micrograph)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
16:9 widescreen authentic unprocessed raw epifluorescence wet-mount optical photomicrograph of a living botanical leaf epidermis peel captured through a 40x apochromatic glass objective. Filling 100% of the frame edge-to-edge (x=0-100%, y=0-100%) in soft luminous teal-indigo water, undulating interlocking jigsaw-puzzle-shaped translucent cyan-blue epidermal cell walls frame four paired kidney-bean-shaped stomatal guard cells spaced naturally across x=22-78%, y=22-78%—each guard-cell pair cradling a gentle lens-shaped open breathing pore and glowing softly inside with tiny warm coral-red and ruby-magenta spherical chloroplasts via natural chlorophyll autofluorescence! Optical aesthetics: soft unprocessed wet-slide fluorescence microscopy with shallow depth of field (outer corners gently softening into dreamy turquoise-and-coral optical blur), soft diffraction-limited cell walls, milky biological translucency, low-to-moderate contrast, and fine natural camera grain. Strictly NO digital sharpening, NO harsh vector outlines, NO HDR overprocessing, zero scale bars, zero text, full-bleed edge-to-edge micrograph, no borders.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g03-deepmind.jpg" width="700" alt="Official Google example image (G-03)">
</div>

<sub>Image: Microscopic view of plant stomata with red guard cells.</sub>

#### 📌 Details

- **Source:** [Google DeepMind — Nano Banana 3](https://deepmind.google/models/nano-banana/nano-banana-3/) · Capabilities carousel, slide 4
- **Capability:** Capabilities (real-world knowledge)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-04: Red onion cells in plasmolysis (brightfield micrograph)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
16:9 widescreen authentic unprocessed raw brightfield wet-mount optical photomicrograph captured through a 40x glass microscope objective in soft warm pearlescent Köhler illumination, showing living red-onion (Allium cepa) epidermal cells undergoing gentle partial plasmolysis on a glass slide. Filling 100% of the canvas edge-to-edge (x=0-100%, y=0-100%) in luminous warm ivory-white water, elongated brick-like translucent double-layered plant cell walls frame softly rounded, pillowy central vacuoles tinted naturally in delicate watercolor shades of dusty orchid-violet, soft rose-plum, pale lilac, and translucent blush anthocyanin pigment, with faint round pale nuclei visible inside several cells while outer margin cells soften gently into shallow microscope optical blur! Optical aesthetics: gentle classroom-to-gallery wet-slide brightfield microscopy with soft diffraction-limited cell walls, smooth watercolor-like biological translucency, low natural contrast, and subtle analog grain. Strictly NO digital sharpening, NO harsh outlines, NO HDR overprocessing, zero scale bars, zero text, full-bleed edge-to-edge micrograph, no borders.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g04-deepmind.jpg" width="700" alt="Official Google example image (G-04)">
</div>

<sub>Image: Microscopic view of plasmolysis in red onion epidermal cells, showing shrunken purple prot</sub>

#### 📌 Details

- **Source:** [Google DeepMind — Nano Banana 3](https://deepmind.google/models/nano-banana/nano-banana-3/) · Capabilities carousel, slide 5
- **Capability:** Capabilities (real-world knowledge)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-05: Pamukkale terraces as layered cut-paper relief

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
16:9 widescreen macro studio photograph of an intricate, physical 3D layered cut-paper architectural and topographic relief sculpture depicting the cascading travertine terraces of Pamukkale, Turkey, from a steep 45-degree downward aerial angle with zero sky so sculpted basins fill 100% of the canvas edge-to-edge. Follow this exact spatial layout: sweeping diagonally across the frame from upper-left to lower-right cascade dozens of organically scalloped oval and crescent-shaped mineral pools connected by curving stepped terrace rims, narrow walkways, and flowing mineral ledges. Build every terrace, ridge, and foreground slope from hundreds of precision-die-cut layers of thick matte warm ivory, alabaster-cream, and chalk-white cardstock stacked like topographic contour strata with crisp visible 1-2mm paper edges, while steep cylindrical basin walls drape downward in finely pleated, fluted vertical paper-curtain ribs resembling carved stalactites. Form the recessed pool interiors from concentric descending stepped paper contour rings in graduated matte oceanic teal, deep slate-turquoise, seafoam-aqua, and pale mint-teal—deepest dark teal at the pool centers stepping outward to lighter aqua rims. Illuminate with crisp directional morning studio lighting from the upper-left, casting sharp realistic miniature physical shadows between every stacked cardstock contour edge, deep into the tiered pool basins, and beneath fluted overhangs, highlighting tactile matte paper fiber and razor-sharp paper-engineering craft.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g05-deepmind.jpg" width="700" alt="Official Google example image (G-05)">
</div>

<sub>Image: A stylized 3D render of tiered travertine pools, featuring layered, concentric turquoise w</sub>

#### 📌 Details

- **Source:** [Google DeepMind — Nano Banana 3](https://deepmind.google/models/nano-banana/nano-banana-3/) · Capabilities carousel, slide 6
- **Capability:** Capabilities (real-world knowledge)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-06: Casa do Penedo in watercolor and ink

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
16:9 widescreen traditional hand-painted watercolor and fine-ink landscape illustration of Casa do Penedo in Portugal's Serra de Fafe highlands, painted on textured cold-press off-white cotton watercolor paper. Follow this exact spatial layout: an open afternoon sky spans x=0-100%, y=0-44% above misty blue-green rolling mountain ridges and tiny distant wind turbines along x=74-100%, y=54-72%. Set across x=12-80%, y=22-76% from a pulled-back hillside vantage, Casa do Penedo sits wedged tightly between its two massive granite monoliths: across x=12-50%, y=26-76% rises the wide, bulky rounded left boulder; pinched inside the narrow crevice across x=48-61%, y=42-76% stands the rough stone-aggregate center wall pierced solely by four small dark iron-barred windows (two narrow horizontal eaves windows above, one slim vertical lower-left window, and one tiny lower-right square window); spanning down-right across x=26-67%, y=22-45% slopes the steep pitched clay-tile roof beneath a slender vertical chimney at x=56-58%, y=25-35%; and pressed flush across x=60-80%, y=45-76% leans the sharply sloped right granite boulder. Grassy turf, weathered flat granite outcrops, and smaller far-left boulders stretch across x=0-100%, y=72-100%. Render the sky with airy wet-on-wet washes of pale slate-blue and misty cerulean blooming softly around unpainted cream-white cumulus clouds. Paint the boulders with mottled translucent washes of cool slate-grey, warm putty-beige, dusty taupe, and muted sage-moss lichen patches, showing subtle dry-brush grain and natural watercolor edge blooms along shadowed overhangs. Wash the pitched roof in warm terracotta-rust, burnt sienna, and dusty rose-ochre over delicate sepia-charcoal ink tile lines, and paint the grassy hillside with fresh sunlit olive-green, moss, and warm yellow-ochre brushstrokes fading into pale cerulean-teal distant ridges. Keep contours crisp yet delicate with understated fine-ink linework, preserving authentic pigment granulation, soft bleed edges, and natural paper tooth.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g06-deepmind.jpg" width="700" alt="Official Google example image (G-06)">
</div>

<sub>Image: Watercolor painting of a stone house built between giant boulders on a grassy hill.</sub>

#### 📌 Details

- **Source:** [Google DeepMind — Nano Banana 3](https://deepmind.google/models/nano-banana/nano-banana-3/) · Capabilities carousel, slide 7
- **Capability:** Capabilities (real-world knowledge)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-07: Socotra dragon’s blood tree

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
16:9 widescreen ultra-wide 16mm rectilinear botanical landscape photograph captured from a steep low worm's-eye limestone-ledge elevation on the sun-drenched Diksam Plateau of Socotra Island, Yemen, delivering razor-sharp deep focus across architectural pale forked branches, spiked sword-leaf canopies, and bleached white karst boulders against a dazzling bright turquoise-cerulean sky. Follow this exact spatial layout: luminous vibrant cerulean-blue sky grading downward into bright airy pale-aqua desert horizon light fills over 62% of the canvas across the left half (x=0-52%, y=0-76%) and upper sky margin (y=0-14%). Rising monumentally off-center right across x=34-94%, y=12-90% stands an authentic solitary ancient Socotra Dragon's Blood Tree (Dracaena cinnabari) viewed steeply upward from beneath its sculpted canopy so its unmistakable thick pale-grey bark trunk (x=58-70%, y=52-90%) splits explosively upward into a dense symmetrical upturned umbrella dome of hundreds of tightly packed pale-ochre dichotomous forked limbs capped by a crisp flat-topped cushion of spiky blue-green sword leaves spanning x=34-94%, y=12-48%. Across the lower foreground (y=72-100%) stretch sun-bleached chalky cream-white limestone slabs, terracotta gravel, and two smaller distant umbrella-crowned dragon trees dotting the bright arid ridge far left at x=12-28%, y=64-78% for unmistakable scale. Bright crisp morning Arabian Sea sunlight from upper-left at 10 o'clock blazes directly across the bleached limestone rocks and pale branch underside while casting crisp cool sapphire shadows strictly rightward across the plateau (x=68-100%, y=80-98%). Overall contrast is bright, crisp desert-sun clarity pairing sculptural ivory-grey branches and sage-emerald foliage against electric cerulean sky.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g07-deepmind.jpg" width="700" alt="Official Google example image (G-07)">
</div>

<sub>Image: A dragon's blood tree on a rocky landscape under a clear blue sky.</sub>

#### 📌 Details

- **Source:** [Google DeepMind — Nano Banana 3](https://deepmind.google/models/nano-banana/nano-banana-3/) · Capabilities carousel, slide 8
- **Capability:** Capabilities (real-world knowledge)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

<a id="cloud-prompting-guide"></a>

### 📍 Google Cloud Blog — The ultimate Nano Banana 3 prompting guide

Source: [https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)

### G-08: Prompt edit: reupholster a cobalt sofa in terracotta bouclé

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Reupholster the cobalt sofa in this Milanese design gallery in warm terracotta bouclé (#C86D49) and swap the green marble plinth for honed travertine. Keep the amber Murano glass lamp, glass vessels, terrazzo floor, daylight, and camera angle identical.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig02.jpg" width="700" alt="Official Google example image (G-08)">
</div>

<sub>Image: Figure 02 (column 1 “Prompt”): before/after of the prompt-only edit</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 1. Precise edits: prompt, sketch, or mask › Prompt edit
- **Capability:** Precise edits
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-09: Sketch annotation: move a lounge chair and swap a cube for a floor lamp

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Move the cognac leather tubular-chrome lounge chair inside the dashed blue circle across to the sunlit window where the blue arrow points, angled inward toward the coffee table. Replace the wooden cube circled in red with an arched brushed-chrome floor lamp. Remove all drawn marks and match the room's daylight and shadows.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig02.jpg" width="700" alt="Official Google example image (G-09)">
</div>

<sub>Image: Figure 02 (column 2 “Sketch”): annotated input and result</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 1. Precise edits: prompt, sketch, or mask › Sketch annotation
- **Capability:** Precise edits
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-10: Mask edit: replace masked jeans with a pleated midi skirt

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Replace only the masked jeans with the pleated black wool midi skirt from image 2. Keep the leather trench coat, pose, and concrete steps locked.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig02.jpg" width="700" alt="Official Google example image (G-10)">
</div>

<sub>Image: Figure 02 (column 3 “Mask”): masked input, product reference and result</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 1. Precise edits: prompt, sketch, or mask › Mask edit
- **Capability:** Precise edits
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-11: In-place extraction: apparel cutouts from a street-style shot

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Extract each apparel item from this candid street-style shot onto a transparent background, reconstructing hidden sections ghost-mannequin style with crisp edges and no cast shadow.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig03.jpg" width="700" alt="Official Google example image (G-11)">
</div>

<sub>Image: Figure 03: transparent cutouts extracted from a lifestyle shot</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 2. Transparent images and cutouts › In-place extraction
- **Capability:** Transparent images and cutouts
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-12: Die-cut sticker: “99.99% UPTIME” cloud badge

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Die-cut matte vinyl sticker for a cloud platform: circular Swiss-grid badge in electric cobalt (#1626C7) and white with a vermilion (#FF4D00) dot, reading "99.99% UPTIME" and "GLOBAL CLOUD", surrounded by a thick even white die-cut contour. Crisp edges, generous margin on all sides, isolated on a transparent background. No cast shadow.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig04.jpg" width="700" alt="Official Google example image (G-12)">
</div>

<sub>Image: Figure 04: die-cut sticker on transparency</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 2. Transparent images and cutouts › Die-cut stickers
- **Capability:** Transparent images and cutouts
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-13: MOTION poster decomposed into 4 aligned layers

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Decompose this 16:9 poster into 4 aligned layers on the original canvas: Layer 1 clean inpainted warm plaster wall with the diagonal window shadow; Layer 2 transparent PNG of ONLY the giant bold "MOTION" headline with the hidden middle letters "O", "T", and "I" fully restored behind the shoe; Layer 3 transparent PNG of ONLY the floating sculptural running shoe; Layer 4 transparent PNG of the corner metadata text. Keep every layer at its exact original position and size.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig05.jpg" width="700" alt="Official Google example image (G-13)">
</div>

<sub>Image: Figure 05: poster decomposed into layers and recomposed</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 3. Layer decomposition › Decompose → instantly re-compose an ad
- **Capability:** Layer decomposition
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-14: Adventure-game key art decomposed into 4 parallax depth layers

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Decompose this 16:9 adventure-game key art into 4 aligned depth layers for 2.5D parallax: Layer 1 clean inpainted golden sky, mountains, and valley with the bridge, traveler, and pine trees removed; Layer 2 transparent PNG of ONLY the ancient sandstone viaduct with the hidden stone arch behind the traveler reconstructed; Layer 3 transparent PNG of ONLY the traveler in the orange cloak and mossy cliff ledge; Layer 4 transparent PNG of ONLY the right-edge foreground pine tree and ferns. Keep exact original positions and scale.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig06.jpg" width="700" alt="Official Google example image (G-14)">
</div>

<sub>Image: Figure 06: key art split into 2.5D parallax layers</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 3. Layer decomposition › Decomposed transparent parallax layers
- **Capability:** Layer decomposition
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-15: New layered ad: “In your own world.” headphone campaign

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Turn this editorial portrait wearing over-ear headphones into a layered 16:9 campaign ad with editable vector text layers. Left side in warm white (#FAF5EE) Google Sans Display: "In your own world."; smaller subline beneath: "Noise-canceling headphones". Keep the subject, burgundy knit polo, armchair, lamp, vinyl shelves, and warm wood lighting untouched. No other text.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig07.jpg" width="700" alt="Official Google example image (G-15)">
</div>

<sub>Image: Figure 07: layered SVG examples with editable text</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 4. Layered SVG with editable text › New layered ad
- **Capability:** Layered SVG with editable text
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-16: Convert an existing slide into a layered SVG

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Rebuild this slide as a layered SVG with live editable text layers for the headline, stat, and labels, keeping the sourdough photograph on its own layer.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig07.jpg" width="700" alt="Official Google example image (G-16)">
</div>

<sub>Image: Figure 07: layered SVG examples with editable text</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 4. Layered SVG with editable text › Convert an existing slide
- **Capability:** Layered SVG with editable text
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-17: Wrap a flat label onto a blank can (HEX ink and text)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Wrap the label from image 2 around the blank aluminum can in image 1 in satin #E2F13B ink with cobalt #1626C7 text, leaving the silver lid exposed and bending the wavy lettering under the water droplets.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig08.jpg" width="700" alt="Official Google example image (G-17)">
</div>

<sub>Image: Figure 08: label wrapped onto can and HEX flavor variants</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 5. Brand control: exact colors, curved packaging typography, fonts, and localization › Step 1
- **Capability:** Brand control (HEX colors, packaging)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-18: Branch HEX flavor variants and a squeezed can

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Branch Tart Cherry (#E62429), Matcha Mint (#25B567), and a finished, popped-tab Wild Berry (#8C52FF) can be heavily squeezed sideways so every letter creases across the crushed metal.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig08.jpg" width="700" alt="Official Google example image (G-18)">
</div>

<sub>Image: Figure 08: label wrapped onto can and HEX flavor variants</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 5. Brand control: exact colors, curved packaging typography, fonts, and localization › Step 2
- **Capability:** Brand control (HEX colors, packaging)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-19: Reference font matching: “NEXT” and “RISE” headline

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Re-set only the headline words "NEXT" and "RISE" in image 1 to match the heavy slab-serif specimen in image 2, keeping height, color, milestones, and lighting identical.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig09.jpg" width="700" alt="Official Google example image (G-19)">
</div>

<sub>Image: Figure 09: headline re-set to match a font specimen</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 5. Brand control: exact colors, curved packaging typography, fonts, and localization › Reference font matching
- **Capability:** Brand control (fonts)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-20: Localize a cloud platform slide into Spanish

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Localize all English text on this Swiss-grid cloud platform slide into Spanish ("PLATAFORMA CLOUD · 2026", "LANZA MÁS RÁPIDO. CERO CAÍDAS.", "12 ms red global · SLA 99.99%", and the tiny printed "RED GLOBAL" label on the white anodized aluminum telemetry dial). Keep the drafting grid, vermilion rotary knob, and studio shadow identical.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig10.jpg" width="700" alt="Official Google example image (G-20)">
</div>

<sub>Image: Figure 10: slide localized into Spanish</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 5. Brand control: exact colors, curved packaging typography, fonts, and localization › Multilingual localization
- **Capability:** Localization
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-21: Search-grounded “BEAN TO BAR” process slide

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Search for typical fermentation, roasting, conching, and tempering times and temperatures for single-origin dark chocolate, then design a 16:9 five-stage process slide titled "BEAN TO BAR" with rounded photo cards and verified timings and temperatures beneath each stage.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-guide-fig14.jpg" width="700" alt="Official Google example image (G-21)">
</div>

<sub>Image: Figure 14: search-grounded infographic</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 7. 8K output and real-world grounding › Search-grounded infographic
- **Capability:** 8K and real-world grounding
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-22: Summarize a PDF into an executive slide

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Summarize the three Q3 growth drivers from this PDF into a clean 16:9 executive slide in #1A73E8 and #1F1F1F.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Cloud Blog — The ultimate Nano Banana 3 prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · Prompting frameworks for new capabilities › 7. 8K output and real-world grounding › Video or PDF
- **Capability:** 8K and real-world grounding
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

<a id="cloud-developers-guide"></a>

### 📍 Google Cloud Blog — Developer's guide to Nano Banana 3

Source: [https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3)

The “Direct upsampling” section has no text prompt, so it is not listed.

### G-23: Rain-slicked street photo with “STYLE” bubble lettering

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Grainy street photography. A woman in large dark sunglasses strides down a rain-slicked city sidewalk in late afternoon, dark overcoat with the collar up, scarf trailing. Shot on a 35mm lens at chest height with a slow panned exposure. She sits left of frame, walking into open space. Large white pillowy bubble lines curve around her to trace her silhouette. Along the lines, the word STYLE appears once along her silhouette in the same inflated white bubble lettering.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-devs-fig01-Image-Gen.jpg" width="700" alt="Official Google example image (G-23)">
</div>

<sub>Image: Official figure 01-Image-Gen</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3) · Image generation
- **Capability:** Image generation
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-24: Die-cut sticker of a rocket launching (transparent background)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A die-cut sticker of a rocket launching
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-devs-fig02-Sticker.jpg" width="700" alt="Official Google example image (G-24)">
</div>

<sub>Image: Official figure 02-Sticker</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3) · Transparent backgrounds
- **Capability:** Transparent backgrounds
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-25: Search-grounded typographic flyer for Google Cloud Next 2027

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Generate a typographic flyer for Google Cloud Next 2027. Include only the event title, dates, and location, without any additional text, logos, or graphics, rendered in clean white Google Sans text centered against a solid plain black background.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-devs-fig03-Search.jpg" width="700" alt="Official Google example image (G-25)">
</div>

<sub>Image: Official figure 03-Search</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3) · Tool use for image generation
- **Capability:** Tool use (web + image search)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-26: Search-query graphic from a YouTube video

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Generate a graphic of all the search queries in this video. Use a light blue and white color theme.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-devs-fig04-Video.jpg" width="700" alt="Official Google example image (G-26)">
</div>

<sub>Image: Official figure 04-Video</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3) · Reference media › Video-to-image generation
- **Capability:** Video-to-image
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-27: Multi-reference outfit on cardstock with a giant paperclip

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Generate an image of a woman wearing white pants, a navy blue shirt, a cropped trench coat, and black boots. She's carrying a black bag. The outline of the woman is cropped against a piece of cardstock with a giant paperclip attached at the top.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-devs-fig05-Ref-Images.jpg" width="700" alt="Official Google example image (G-27)">
</div>

<sub>Image: Official figure 05-Ref-Images</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3) · Reference media › Multi-reference image generation
- **Capability:** Multi-reference
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-28: Seattle Sasquatch logo, two-turn chat edit

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt — Turn 1

```text
Professional sports logo for a fictitious Seattle basketball team called the Seattle Sasquatch. A stylized, fierce Bigfoot mascot bursting out from behind a basketball, holding a pine tree. Modern athletic branding, sharp angles, bold clean outlines. Color palette: moss green, cedar brown, and copper. Vector art, athletic typography, isolated on a solid black background.
```

#### 📝 Prompt — Turn 2

```text
Change the tree to an umbrella.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-devs-fig06-Chat.jpg" width="700" alt="Official Google example image (G-28)">
</div>

<sub>Image: Official figure 06-Chat</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3) · Image editing › Chat-based iterative editing with text descriptions
- **Capability:** Chat-based iterative editing
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-29: Mask edit: royal blue leather stripes with emerald centers

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Add vertical royal blue leather stripes with a narrower emerald green stripe centered inside each.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-devs-fig07-Mask.jpg" width="700" alt="Official Google example image (G-29)">
</div>

<sub>Image: Official figure 07-Mask</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3) · Image editing › Mask-based editing
- **Capability:** Mask-based editing
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-30: Decompose the layers in an apartment-room image

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Decompose the layers in this image.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-devs-fig08-Layers.jpg" width="700" alt="Official Google example image (G-30)">
</div>

<sub>Image: Official figure 08-Layers</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3) · Image editing › Layer decomposition
- **Capability:** Layer decomposition
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-31: VIBE magazine winter cover as an editable layered SVG

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Generate a winter issue cover for VIBE magazine based on the style guide. The cover should feature a sketch illustration of a person wearing a winter coat. Aside from the VIBE title, include only these two subtitles with no other text: WARMTH MEETS WILD: Winter's New Palette and BOLD & BEAUTIFUL: The Return of Statement Patterns.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/cloud-devs-fig09-SVG.jpg" width="700" alt="Official Google example image (G-31)">
</div>

<sub>Image: Official figure 09-SVG</sub>

#### 📌 Details

- **Source:** [Google Cloud Blog — Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3) · Image editing › Editable layered SVG
- **Capability:** Editable layered SVG
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

## 📖 Community Prompts

_Coming soon._
