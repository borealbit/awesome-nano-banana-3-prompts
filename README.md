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
- **[Gemini API docs — Nano Banana image generation (Nano Banana 3 features)](#gemini-api-features)** — 18 entries (16 with official images)
- **[Gemini API docs — Prompting guide and strategies (general)](#gemini-api-prompting-guide)** — 14 entries (13 with official images)
- **[Google Gemini cookbook — Get Started with Nano Banana (prompt recipes, mostly prompt-only)](#cookbook)** — 31 entries (1 with official images)

**Total: 94 official entries.**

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
| [G-32](#g-32-photosynthesis-kids-cookbook-infographic-then-translated-to-spanish) | Photosynthesis kids-cookbook infographic, then translated to Spanish | Multi-turn editing | ✅ |
| [G-33](#g-33-transparent-rgba-steampunk-compass-game-icon) | Transparent RGBA steampunk compass game icon | Transparent RGBA | ✅ |
| [G-34](#g-34-edit-a-transparent-png-brass-compass-to-verdigris-copper) | Edit a transparent PNG: brass compass to verdigris copper | Transparent RGBA | ✅ |
| [G-35](#g-35-kyoto-poster-decomposed-into-4-registered-layers) | KYOTO poster decomposed into 4 registered layers | Layer decomposition | ✅ |
| [G-36](#g-36-studio-scene-mug--eucalyptus-decomposed-into-3-layers) | Studio scene (mug + eucalyptus) decomposed into 3 layers | Layer decomposition | — |
| [G-37](#g-37-re-composite-swap-the-studio-background-layer) | Re-composite: swap the studio background layer | Layer decomposition | — |
| [G-38](#g-38-extract-the-red-espresso-machine-onto-transparency) | Extract the red espresso machine onto transparency | Object segmentation | ✅ |
| [G-39](#g-39-extract-3-living-room-objects-in-one-call) | Extract 3 living-room objects in one call | Object segmentation | ✅ |
| [G-40](#g-40-red-box-markup-extract-only-the-marked-bottle) | Red-box markup: extract only the marked bottle | Object segmentation | ✅ |
| [G-41](#g-41-instance-segmentation-color-coded-corn-kernels) | Instance segmentation: color-coded corn kernels | Dense visual perception | ✅ |
| [G-42](#g-42-monocular-metric-depth-map-rainbow-gradient) | Monocular metric depth map (rainbow gradient) | Dense visual perception | ✅ |
| [G-43](#g-43-camera-space-3d-surface-normals-of-a-vintage-portrait) | Camera-space 3D surface normals of a vintage portrait | Dense visual perception | ✅ |
| [G-44](#g-44-paris-jazz-2026-layered-svg-poster) | “PARIS JAZZ 2026” layered SVG poster | Layered SVG | ✅ |
| [G-45](#g-45-hard-mask-edit-cracked-blue-mug-to-terracotta-mug) | Hard mask edit: cracked blue mug to terracotta mug | Hard mask editing | ✅ |
| [G-46](#g-46-office-group-photo-from-up-to-14-reference-images) | Office group photo from up to 14 reference images | Multi-reference | ✅ |
| [G-47](#g-47-search-grounded-5-day-san-francisco-weather-chart) | Search-grounded 5-day San Francisco weather chart | Search grounding | ✅ |
| [G-48](#g-48-poster-from-a-youtube-video) | Poster from a YouTube video | Video-to-image | ✅ |
| [G-49](#g-49-da-vinci-style-anatomical-monarch-butterfly-up-to-8k) | Da Vinci-style anatomical Monarch butterfly (up to 8K) | High resolution (up to 8K) | ✅ |
| [G-50](#g-50-photorealistic-coral-reef-with-a-sea-turtle) | Photorealistic coral reef with a sea turtle | General prompting guide — Photorealistic scenes | — |
| [G-51](#g-51-kawaii-red-panda-sticker) | Kawaii red panda sticker | General prompting guide — Stylized illustrations & stickers | ✅ |
| [G-52](#g-52-the-daily-grind-coffee-shop-logo) | “The Daily Grind” coffee shop logo | General prompting guide — Accurate text in images | ✅ |
| [G-53](#g-53-studio-product-shot-of-a-matte-black-ceramic-mug) | Studio product shot of a matte black ceramic mug | General prompting guide — Product mockups | ✅ |
| [G-54](#g-54-minimalist-red-maple-leaf-with-negative-space) | Minimalist red maple leaf with negative space | General prompting guide — Minimalist & negative space | ✅ |
| [G-55](#g-55-3-panel-noir-comic-from-a-character-image) | 3-panel noir comic from a character image | General prompting guide — Sequential art | ✅ |
| [G-56](#g-56-search-grounded-arsenal-champions-league-graphic) | Search-grounded Arsenal Champions League graphic | General prompting guide — Grounding with Google Search | ✅ |
| [G-57](#g-57-add-a-knitted-wizard-hat-to-a-cat-photo) | Add a knitted wizard hat to a cat photo | General prompting guide — Adding and removing elements | ✅ |
| [G-58](#g-58-inpainting-blue-sofa-to-brown-leather-chesterfield) | Inpainting: blue sofa to brown leather chesterfield | General prompting guide — Inpainting | ✅ |
| [G-59](#g-59-style-transfer-city-street-in-van-gogh-starry-night-style) | Style transfer: city street in Van Gogh “Starry Night” style | General prompting guide — Style transfer | ✅ |
| [G-60](#g-60-combine-a-dress-image-and-a-model-image) | Combine a dress image and a model image | General prompting guide — Advanced composition | ✅ |
| [G-61](#g-61-put-a-logo-on-a-t-shirt-preserving-the-face) | Put a logo on a T-shirt, preserving the face | General prompting guide — Detail preservation | ✅ |
| [G-62](#g-62-pencil-sketch-of-a-car-to-a-polished-concept-car-photo) | Pencil sketch of a car to a polished concept-car photo | General prompting guide — Bring something to life | ✅ |
| [G-63](#g-63-character-consistency-profile-view-of-a-man) | Character consistency: profile view of a man | General prompting guide — Character consistency | ✅ |
| [G-64](#g-64-siamese-cat-with-mismatched-eyes) | Siamese cat with mismatched eyes | Basic text-to-image | — |
| [G-65](#g-65-side-scroller-forest-scene-generated-directly-as-3-layers) | Side-scroller forest scene generated directly as 3 layers | Multi-layer generation | — |
| [G-66](#g-66-da-vinci-style-monarch-butterfly-resolution-settings) | Da Vinci-style Monarch butterfly (resolution settings) | Resolution 1K–8K | — |
| [G-67](#g-67-alpine-cabin-1k-draft-refine-then-direct-4k-upscale) | Alpine cabin: 1K draft, refine, then direct 4K upscale | Direct upscaling | — |
| [G-68](#g-68-futuristic-city-inside-a-glass-bottle-thinking-levels) | Futuristic city inside a glass bottle (thinking levels) | Thinking levels | — |
| [G-69](#g-69-search-grounded-5-day-tokyo-weather-chart) | Search-grounded 5-day Tokyo weather chart | Search grounding | — |
| [G-70](#g-70-scientific-illustration-of-a-polychaete-worm-on-coral) | Scientific illustration of a polychaete worm on coral | Image search grounding | — |
| [G-71](#g-71-toy-fox-figurine-three-turn-conversational-edit) | Toy fox figurine: three-turn conversational edit | Multi-turn editing | — |
| [G-72](#g-72-einstein-infographic-in-spanish-then-translated-to-japanese) | Einstein infographic in Spanish, then translated to Japanese | Multilingual text editing | — |
| [G-73](#g-73-edit-a-transparent-compass-verdigris-copper-with-gold-rivets) | Edit a transparent compass: verdigris copper with gold rivets | Transparent image editing | — |
| [G-74](#g-74-toy-candy-car-blending-two-images) | Toy candy car blending two images | Multi-image blending | — |
| [G-75](#g-75-marketing-photoshoot-of-items-on-a-wooden-table) | Marketing photoshoot of items on a wooden table | Multi-image blending | — |
| [G-76](#g-76-hard-mask-edit-car-to-vintage-red-convertible) | Hard mask edit: car to vintage red convertible | Hard mask editing | — |
| [G-77](#g-77-extract-only-the-car-onto-transparency) | Extract only the car onto transparency | Object extraction | — |
| [G-78](#g-78-extract-3-candy-objects-as-centered-cutouts) | Extract 3 candy objects as centered cutouts | Object extraction | — |
| [G-79](#g-79-red-box-markup-extract-the-marked-object) | Red-box markup: extract the marked object | Object extraction | — |
| [G-80](#g-80-kyoto-travel-poster-source-image-for-decomposition) | KYOTO travel poster (source image for decomposition) | Layer decomposition | — |
| [G-81](#g-81-sprite-sheet-3x3-jumping-animation-grid) | Sprite sheet: 3x3 jumping animation grid | Prompt recipe: sprites | ✅ |
| [G-82](#g-82-vintage-movie-poster-from-a-video) | Vintage movie poster from a video | Prompt recipe: video-to-image | — |
| [G-83](#g-83-how-to-bake-macarons-interleaved-text-and-images) | How to bake macarons (interleaved text and images) | Prompt recipe: visual story | — |
| [G-84](#g-84-back-to-the-80s) | Back to the 80s | Prompt recipe | — |
| [G-85](#g-85-mini-figurine-on-a-desk) | Mini-figurine on a desk | Prompt recipe | — |
| [G-86](#g-86-pop-art-sticker) | Pop Art sticker | Prompt recipe | — |
| [G-87](#g-87-60s-fashion-editorial-fusion) | 60s fashion editorial fusion | Prompt recipe | — |
| [G-88](#g-88-colorize-and-restore-a-photograph) | Colorize and restore a photograph | Prompt recipe | — |
| [G-89](#g-89-google-map-view-from-the-red-arrow) | Google Map: view from the red arrow | Prompt recipe | — |
| [G-90](#g-90-isometric-landmark-in-retro-game-style) | Isometric landmark in retro game style | Prompt recipe | — |
| [G-91](#g-91-search-grounded-isometric-pixel-art-of-tokyo-skytree) | Search-grounded isometric pixel art of Tokyo Skytree | Prompt recipe | — |
| [G-92](#g-92-sonnets-infographic-with-a-banana-sonnet) | Sonnets infographic with a banana sonnet | Prompt recipe | — |
| [G-93](#g-93-broadway-theater-program) | Broadway theater program | Prompt recipe | — |
| [G-94](#g-94-this-is-fine-meme-in-papier-mâché) | “This is fine” meme in papier-mâché | Prompt recipe | — |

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

<a id="gemini-api-features"></a>

### 📍 Gemini API docs — Nano Banana image generation (Nano Banana 3 features)

Source: [https://ai.google.dev/gemini-api/docs/image-generation](https://ai.google.dev/gemini-api/docs/image-generation)

### G-32: Photosynthesis kids-cookbook infographic, then translated to Spanish

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt — Turn 1

```text
Create a vibrant infographic that explains photosynthesis as if it were a recipe for a plant's favorite food. Show the "ingredients" (sunlight, water, CO2) and the "finished dish" (sugar/energy). The style should be like a page from a colorful kids' cookbook, suitable for a 4th grader.
```

#### 📝 Prompt — Turn 2

```text
Update this infographic to be in Spanish. Do not change any other elements of the image.
```

#### 🖼️ Output

<div align="center">

**Turn 1 output**

<img src="assets/official/g-32-apidocs-1.jpg" width="700" alt="Turn 1 output — official Google example image (G-32)">

**Turn 2 output (Spanish)**

<img src="assets/official/g-32-apidocs-2.jpg" width="700" alt="Turn 2 output (Spanish) — official Google example image (G-32)">

</div>

<sub>Image: AI-generated infographic about photosynthesis / AI-generated infographic of photosynthesis in Spanish</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#multi-turn-image-editing) · Features of Nano Banana › Multi-turn image editing
- **Capability:** Multi-turn editing
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-33: Transparent RGBA steampunk compass game icon

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A brass steampunk compass game icon with crisp silhouette edges, zero white outline, zero outer glow, and zero drop shadow.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-34-apidocs-1.jpg" width="700" alt="Official Google example image (G-33)">
</div>

<sub>Image: Generated transparent RGBA steampunk compass icon on a checkerboard background on the left, edited into weathered verdigris copper with the silhouette and alpha channel preserved on the right</sub>

<sub>Shared official figure: left = this generated transparent RGBA icon, right = the edited verdigris version (see G-34).</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#generate-transparent-asset) · Features of Nano Banana › Generate a transparent RGBA asset
- **Capability:** Transparent RGBA
- **Images:** official figure shown above
- **Model:** Nano Banana 3
- **Note:** Also in the Google Gemini cookbook (“Native transparency (RGBA PNG)”), same text.

---

### G-34: Edit a transparent PNG: brass compass to verdigris copper

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Turn the brass into weathered verdigris copper. Keep the original silhouette and transparency intact.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-34-apidocs-1.jpg" width="700" alt="Official Google example image (G-34)">
</div>

<sub>Image: Generated transparent RGBA steampunk compass icon on a checkerboard background on the left, edited into weathered verdigris copper with the silhouette and alpha channel preserved on the right</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#edit-transparent-png) · Features of Nano Banana › Edit an existing transparent PNG
- **Capability:** Transparent RGBA
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-35: KYOTO poster decomposed into 4 registered layers

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Decompose this image into 4 separate full-canvas registered layers, keeping every element at its EXACT original pixel coordinates and scale (do not re-center, enlarge, or crop any layer): (1) the clean, fully inpainted background with all foreground subjects and text removed, (2) the vermilion torii gate isolated at its exact original position and size on a transparent background, (3) the calico cat and stone lantern isolated at their exact original position and size on a transparent background, and (4) the 'KYOTO' title lettering isolated at its exact original position and size on a transparent background.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-35-apidocs-1.jpg" width="700" alt="Official Google example image (G-35)">
</div>

<sub>Image: Kyoto travel poster decomposed into 4 full-canvas PNG layers: Layer 0 inpainted opaque RGB background, Layer 1 transparent RGBA torii gate midground, Layer 2 transparent RGBA sitting cat foreground, and Layer 3 transparent RGBA title lettering and frame</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#decompose-poster-layers) · Features of Nano Banana › Decompose a poster or graphic layout
- **Capability:** Layer decomposition
- **Images:** official figure shown above
- **Model:** Nano Banana 3
- **Note:** Also in the Google Gemini cookbook (“Decompose an existing photo into transparent layers”), same text.

---

### G-36: Studio scene (mug + eucalyptus) decomposed into 3 layers

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Decompose this studio photo into 3 separate full-canvas registered layers, keeping every element at its exact original pixel coordinates and scale (do not re-center, enlarge, or crop any layer): (1) the clean, fully inpainted studio tabletop and backdrop with the mug and eucalyptus removed, (2) the ceramic coffee mug with its soft contact shadow isolated on a transparent background, and (3) the foreground eucalyptus sprig prop isolated on a transparent background.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#decompose-scene-layers) · Features of Nano Banana › Decompose a product or studio scene
- **Capability:** Layer decomposition
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-37: Re-composite: swap the studio background layer

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Replace the studio tabletop and backdrop with a warm sunlit travertine marble counter and soft morning window light. Keep the camera angle and tabletop horizon line identical.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#recomposite-layers) · Features of Nano Banana › Re-composite and swap a single layer
- **Capability:** Layer decomposition
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-38: Extract the red espresso machine onto transparency

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Segment and extract only the red espresso machine onto a transparent background. Keep the object at its original canvas position, scale, lighting, and edge detail. Remove all other objects, shadows on the counter, and background.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-38-apidocs-1.jpg" width="700" alt="Official Google example image (G-38)">
</div>

<sub>Image: Kitchen counter photo on the left and the extracted red espresso machine isolated onto a transparent checkerboard RGBA PNG at its original canvas position on the right</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#segment-single-object) · Features of Nano Banana › Extract a single object
- **Capability:** Object segmentation
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-39: Extract 3 living-room objects in one call

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Extract 3 separate full-canvas transparent cutouts from this image, returning one image per object in order: (1) the mustard velvet armchair, (2) the ceramic floor lamp on the right, and (3) the potted monstera plant. Keep each object at its original position and scale on a transparent background.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-39-apidocs-1.jpg" width="700" alt="Official Google example image (G-39)">
</div>

<sub>Image: Living room scene on the left and 3 full-canvas transparent RGBA cutouts returned in a single API call on the right: mustard velvet armchair, ceramic floor lamp, and potted monstera plant</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#segment-multiple-objects) · Features of Nano Banana › Extract multiple objects in one call
- **Capability:** Object segmentation
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-40: Red-box markup: extract only the marked bottle

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Image 1 is the clean original photo. Image 2 has a red box around one specific bottle. Extract ONLY the bottle indicated by the red box from Image 1 onto a transparent background, keeping its original canvas position, scale, and glass highlights. Do not include the red box or any neighboring objects.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-40-apidocs-1.jpg" width="700" alt="Official Google example image (G-40)">
</div>

<sub>Image: Clean shelf photo with five bottles plus a copy annotated with a red box around the center clear glass bottle, producing a transparent RGBA cutout of only the selected bottle without any red markup</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#segment-visual-markup) · Features of Nano Banana › Disambiguate crowded scenes with visual markup
- **Capability:** Object segmentation
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-41: Instance segmentation: color-coded corn kernels

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Segment each corn kernel in a distinct solid color, the other pixels will be solid black. No gradients, no borders, just solid colors.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-41-apidocs-1.jpg" width="700" alt="Official Google example image (G-41)">
</div>

<sub>Image: Overhead photo of yellow sweet corn cobs on the left and hundreds of individual corn kernels segmented into distinct flat solid colors on a black background on the right</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#instance-segmentation) · Features of Nano Banana › Instance segmentation
- **Capability:** Dense visual perception
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-42: Monocular metric depth map (rainbow gradient)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Produce a metric depth map of this image using a continuous rainbow gradient: black at 0m, dark red at 0.38m, red at 0.80m, orange at 1.28m, yellow at 1.83m, yellow-green at 2.47m, green at 3.23m, aquamarine at 4.14m, cyan at 5.28m, sky blue at 6.73m, blue at 8.71m, violet at 11.6m, magenta at 16.5m, pink at 27.4m, pale pink at 50m, and white at infinity. Blend depth smoothly without original colors, textures, or shadows. For transparent surfaces like glass, ignore them and predict the depth of the scene behind them.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-42-apidocs-1.jpg" width="700" alt="Official Google example image (G-42)">
</div>

<sub>Image: Hotel room sliding glass window input on the left, through-glass metric depth showing the outdoor deck and river in the center, and first-surface metric depth stopping at the glass plane on the right</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#monocular-metric-depth) · Features of Nano Banana › Monocular metric depth estimation
- **Capability:** Dense visual perception
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-43: Camera-space 3D surface normals of a vintage portrait

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Generate a camera-space 3D surface normal map aligned 1:1 with every pixel of this image (+x right, +y up, +z toward viewer; R = (1 - nx)/2 * 255, G = (1 + ny)/2 * 255, B = (1 + nz)/2 * 255): camera-facing (+Z) is light blue (128, 128, 255), left-facing (-X) is pinkish red (255, 128, 128), right-facing (+X) is teal (0, 128, 128), upward-facing (+Y) is light green (128, 255, 128), downward-facing (-Y) is purple (128, 0, 128), tilted up+camera is pale cyan (128, 218, 218), tilted left+camera is orchid pink (218, 128, 218), and tilted right+camera is medium blue (37, 128, 218), blending smoothly across curves while stripping away all lighting, shadows, and textures. Ignore the paper cracks and creases, and predict the 3D surface normals of the person depicted in the photograph.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-43-apidocs-1.jpg" width="700" alt="Official Google example image (G-43)">
</div>

<sub>Image: Crumpled cracked vintage portrait photo on the left, smooth 3D surface normals of the depicted person in the center, and flat light-blue normals of only the creased paper sheet on the right</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#surface-normals) · Features of Nano Banana › Camera-space 3D surface normals
- **Capability:** Dense visual perception
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-44: “PARIS JAZZ 2026” layered SVG poster

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A minimalist mid-century modern poster for a jazz festival in Paris, bold geometric saxophone silhouette, warm terracotta, navy, and cream palette, clean title 'PARIS JAZZ 2026'.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-44-apidocs-1.jpg" width="700" alt="Official Google example image (G-44)">
</div>

<sub>Image: Layered SVG poster generated with task svg_layering showing a mid-century modern geometric saxophone in terracotta, navy, and cream with editable PARIS JAZZ 2026 vector typography</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#svg-layering) · Features of Nano Banana › Layered SVG generation
- **Capability:** Layered SVG
- **Images:** official figure shown above
- **Model:** Nano Banana 3
- **Note:** Also in the Google Gemini cookbook (“Editable layered SVG generation”), same text.

---

### G-45: Hard mask edit: cracked blue mug to terracotta mug

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Replace the cracked blue mug inside the masked area with a matte terracotta ceramic mug with a carved leaf pattern, matching the soft workshop lighting.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-45-apidocs-1.jpg" width="700" alt="Official Google example image (G-45)">
</div>

<sub>Image: Hard mask-based editing example showing the original cracked blue mug on the left, the binary white-on-black PNG mask in the center, and the edited matte terracotta ceramic mug on the right with unmasked pixels preserved</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#hard-mask-editing) · Features of Nano Banana › Hard mask-based editing
- **Capability:** Hard mask editing
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-46: Office group photo from up to 14 reference images

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
An office group photo of these people, they are making funny faces.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-46-apidocs-1.jpg" width="700" alt="Official Google example image (G-46)">
</div>

<sub>Image: AI-generated office group photo</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#use-14-images) · Features of Nano Banana › Use up to 14 reference images
- **Capability:** Multi-reference
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-47: Search-grounded 5-day San Francisco weather chart

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Visualize the current weather forecast for the next 5 days in San Francisco as a clean, modern weather chart. Add a visual on what I should wear each day
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-47-apidocs-1.jpg" width="700" alt="Official Google example image (G-47)">
</div>

<sub>Image: AI-generated five day weather chart for San Francisco</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#use-with-grounding) · Features of Nano Banana › Grounding with Google Search
- **Capability:** Search grounding
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-48: Poster from a YouTube video

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Generate a poster image that captures the key themes of this video.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-48-apidocs-1.jpg" width="700" alt="Official Google example image (G-48)">
</div>

<sub>Image: AI-generated infographic from a youtube video</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#video-to-image) · Features of Nano Banana › Video-to-image generation (Nano Banana 3, Nano Banana 2.1, 3.1 Flash, and 3.1 Flash Lite)
- **Capability:** Video-to-image
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-49: Da Vinci-style anatomical Monarch butterfly (up to 8K)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Da Vinci style anatomical sketch of a dissected Monarch butterfly. Detailed drawings of the head, wings, and legs on textured parchment with notes in English.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-49-apidocs-1.jpg" width="700" alt="Official Google example image (G-49)">
</div>

<sub>Image: AI-generated Da Vinci style anatomical sketch of a dissected Monarch butterfly.</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#generate-4k-images) · Features of Nano Banana › Generate images up to 8K resolution
- **Capability:** High resolution (up to 8K)
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

<a id="gemini-api-prompting-guide"></a>

### 📍 Gemini API docs — Prompting guide and strategies (general prompting guide)

Source: [https://ai.google.dev/gemini-api/docs/image-generation#prompt-guide](https://ai.google.dev/gemini-api/docs/image-generation#prompt-guide)

General prompting patterns from the docs’ prompting guide, not specific to a Nano Banana 3-only feature.

### G-50: Photorealistic coral reef with a sea turtle

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A photorealistic wide-angle shot of a vibrant coral reef teeming with tropical fish. Crystal-clear turquoise water with sunbeams filtering down from the surface, illuminating a sea turtle gliding gracefully over the coral. Shot from a low perspective with a wide-angle lens. Aspect ratio 16:9.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#1-photorealistic-scenes) · Prompting guide and strategies › Prompts for generating images › 1. Photorealistic scenes
- **Capability:** General prompting guide — Photorealistic scenes
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-51: Kawaii red panda sticker

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A kawaii-style sticker of a happy red panda wearing a tiny bamboo hat. It's munching on a green bamboo leaf. The design features bold, clean outlines, simple cel-shading, and a vibrant color palette. The background must be white.
```

#### 🖼️ Output

<div align="center">

**Output**

<img src="assets/official/g-51-apidocs-1.jpg" width="700" alt="Output — official Google example image (G-51)">

</div>

<sub>Image: Output: A kawaii-style sticker of a happy red...</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#2-stylized-illustrations-stickers) · Prompting guide and strategies › Prompts for generating images › 2. Stylized illustrations & stickers
- **Capability:** General prompting guide — Stylized illustrations & stickers
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-52: “The Daily Grind” coffee shop logo

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Create a modern, minimalist logo for a coffee shop called 'The Daily Grind'. The text should be in a clean, bold, sans-serif font. The color scheme is black and white. Put the logo in a circle. Use a coffee bean in a clever way.
```

#### 🖼️ Output

<div align="center">

**Output**

<img src="assets/official/g-52-apidocs-1.jpg" width="700" alt="Output — official Google example image (G-52)">

</div>

<sub>Image: Output: Create a modern, minimalist logo for a coffee shop called 'The Daily Grind'...</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#3-accurate-text-in-images) · Prompting guide and strategies › Prompts for generating images › 3. Accurate text in images
- **Capability:** General prompting guide — Accurate text in images
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-53: Studio product shot of a matte black ceramic mug

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A high-resolution, studio-lit product photograph of a minimalist ceramic coffee mug in matte black, presented on a polished concrete surface. The lighting is a three-point softbox setup designed to create soft, diffused highlights and eliminate harsh shadows. The camera angle is a slightly elevated 45-degree shot to showcase its clean lines. Ultra-realistic, with sharp focus on the steam rising from the coffee. Square image.
```

#### 🖼️ Output

<div align="center">

**Output**

<img src="assets/official/g-53-apidocs-1.jpg" width="700" alt="Output — official Google example image (G-53)">

</div>

<sub>Image: Output: A high-resolution, studio-lit product photograph of a minimalist ceramic coffee mug...</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#4-product-mockups-commercial-photography) · Prompting guide and strategies › Prompts for generating images › 4. Product mockups & commercial photography
- **Capability:** General prompting guide — Product mockups
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-54: Minimalist red maple leaf with negative space

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A minimalist composition featuring a single, delicate red maple leaf positioned in the bottom-right of the frame. The background is a vast, empty off-white canvas, creating significant negative space for text. Soft, diffused lighting from the top left. Square image.
```

#### 🖼️ Output

<div align="center">

**Output**

<img src="assets/official/g-54-apidocs-1.jpg" width="700" alt="Output — official Google example image (G-54)">

</div>

<sub>Image: Output: A minimalist composition featuring a single, delicate red maple leaf...</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#5-minimalist-negative-space-design) · Prompting guide and strategies › Prompts for generating images › 5. Minimalist & negative space design
- **Capability:** General prompting guide — Minimalist & negative space
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-55: 3-panel noir comic from a character image

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Make a 3 panel comic in a gritty, noir art style with high-contrast black and white inks. Put the character in a humurous scene.
```

#### 🖼️ Input → Output

<div align="center">

**Input**

<img src="assets/official/g-55-apidocs-1.jpg" width="700" alt="Input — official Google example image (G-55)">

**Output**

<img src="assets/official/g-55-apidocs-2.jpg" width="700" alt="Output — official Google example image (G-55)">

</div>

<sub>Image: Input: Input image / Output: Make a 3 panel comic in a gritty, noir art style...</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#6-sequential-art-comic-panel-storyboard) · Prompting guide and strategies › Prompts for generating images › 6. Sequential art (Comic panel / Storyboard)
- **Capability:** General prompting guide — Sequential art
- **Input images:** 1 (shown above, left)
- **Model:** Nano Banana 3

---

### G-56: Search-grounded Arsenal Champions League graphic

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Make a simple but stylish graphic of last night's Arsenal game in the Champion's League
```

#### 🖼️ Output

<div align="center">

**Output**

<img src="assets/official/g-56-apidocs-1.jpg" width="700" alt="Output — official Google example image (G-56)">

</div>

<sub>Image: Output: AI-generated graphic of an Arsenal football score</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#grounding-with-search) · Prompting guide and strategies › Prompts for generating images › 7. Grounding with Google Search
- **Capability:** General prompting guide — Grounding with Google Search
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-57: Add a knitted wizard hat to a cat photo

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Using the provided image of my cat, please add a small, knitted wizard hat on its head. Make it look like it's sitting comfortably and not falling off.
```

#### 🖼️ Input → Output

<div align="center">

**Input**

<img src="assets/official/g-57-apidocs-1.jpg" width="700" alt="Input — official Google example image (G-57)">

**Output**

<img src="assets/official/g-57-apidocs-2.jpg" width="700" alt="Output — official Google example image (G-57)">

</div>

<sub>Image: Input: A photorealistic picture of a fluffy ginger cat... / Output: Using the provided image of my cat, please add a small, knitted wizard</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#1-adding-and-removing-elements) · Prompting guide and strategies › Prompts for editing images › 1. Adding and removing elements
- **Capability:** General prompting guide — Adding and removing elements
- **Input images:** 1 (shown above, left)
- **Model:** Nano Banana 3
- **Note:** The “Prompt” tab on the same page shows a slightly different wording: “Using the provided image of my cat, please add a small, knitted wizard hat on its head. Make it look like it's sitting comfortably and matches the soft lighting of the photo.”

---

### G-58: Inpainting: blue sofa to brown leather chesterfield

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Using the provided image of a living room, change only the blue sofa to be a vintage, brown leather chesterfield sofa. Keep the rest of the room, including the pillows on the sofa and the lighting, unchanged.
```

#### 🖼️ Input → Output

<div align="center">

**Input**

<img src="assets/official/g-58-apidocs-1.jpg" width="700" alt="Input — official Google example image (G-58)">

**Output**

<img src="assets/official/g-58-apidocs-2.jpg" width="700" alt="Output — official Google example image (G-58)">

</div>

<sub>Image: Input: A wide shot of a modern, well-lit living room... / Output: Using the provided image of a living room, change only the blue sofa to be a</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#2-inpainting-semantic-masking) · Prompting guide and strategies › Prompts for editing images › 2. Inpainting (Semantic masking)
- **Capability:** General prompting guide — Inpainting
- **Input images:** 1 (shown above, left)
- **Model:** Nano Banana 3

---

### G-59: Style transfer: city street in Van Gogh “Starry Night” style

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Transform the provided photograph of a modern city street at night into the artistic style of Vincent van Gogh's 'Starry Night'. Preserve the original composition of buildings and cars, but render all elements with swirling, impasto brushstrokes and a dramatic palette of deep blues and bright yellows.
```

#### 🖼️ Input → Output

<div align="center">

**Input**

<img src="assets/official/g-59-apidocs-1.jpg" width="700" alt="Input — official Google example image (G-59)">

**Output**

<img src="assets/official/g-59-apidocs-2.jpg" width="700" alt="Output — official Google example image (G-59)">

</div>

<sub>Image: Input: A photorealistic, high-resolution photograph of a busy city street... / Output: Transform the provided photograph of a modern city street at night...</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#3-style-transfer) · Prompting guide and strategies › Prompts for editing images › 3. Style transfer
- **Capability:** General prompting guide — Style transfer
- **Input images:** 1 (shown above, left)
- **Model:** Nano Banana 3

---

### G-60: Combine a dress image and a model image

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Create a professional e-commerce fashion photo. Take the blue floral dress from the first image and let the woman from the second image wear it. Generate a realistic, full-body shot of the woman wearing the dress, with the lighting and shadows adjusted to match the outdoor environment.
```

#### 🖼️ Input → Output

<div align="center">

**Input 1**

<img src="assets/official/g-60-apidocs-1.jpg" width="700" alt="Input 1 — official Google example image (G-60)">

**Input 2**

<img src="assets/official/g-60-apidocs-2.jpg" width="700" alt="Input 2 — official Google example image (G-60)">

**Output**

<img src="assets/official/g-60-apidocs-3.jpg" width="700" alt="Output — official Google example image (G-60)">

</div>

<sub>Image: Input 1: A blue floral summer dress on a neutral background / Input 2: Full-body shot of a woman with her hair in a bun... / Output: A woman wearing a blue floral summer dress in an outdoor setting</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#4-advanced-composition-combining-multiple-images) · Prompting guide and strategies › Prompts for editing images › 4. Advanced composition: Combining multiple images
- **Capability:** General prompting guide — Advanced composition
- **Input images:** 2 (shown above, left)
- **Model:** Nano Banana 3

---

### G-61: Put a logo on a T-shirt, preserving the face

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Take the first image of the woman with brown hair, blue eyes, and a neutral expression. Add the logo from the second image onto her black t-shirt. Ensure the woman's face and features remain completely unchanged. The logo should look like it's naturally printed on the fabric, following the folds of the shirt.
```

#### 🖼️ Input → Output

<div align="center">

**Input 1**

<img src="assets/official/g-61-apidocs-1.jpg" width="700" alt="Input 1 — official Google example image (G-61)">

**Input 2**

<img src="assets/official/g-61-apidocs-2.jpg" width="700" alt="Input 2 — official Google example image (G-61)">

**Output**

<img src="assets/official/g-61-apidocs-3.jpg" width="700" alt="Output — official Google example image (G-61)">

</div>

<sub>Image: Input 1: A professional headshot of a woman with brown hair and blue eyes... / Input 2: Modern brand identifier with letters G and A / Output: Take the first image of the woman with brown hair, blue eyes, and a neutral</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#5-high-fidelity-detail-preservation) · Prompting guide and strategies › Prompts for editing images › 5. High-fidelity detail preservation
- **Capability:** General prompting guide — Detail preservation
- **Input images:** 2 (shown above, left)
- **Model:** Nano Banana 3

---

### G-62: Pencil sketch of a car to a polished concept-car photo

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Turn this rough pencil sketch of a futuristic car into a polished photo of the finished concept car in a showroom. Keep the sleek lines and low profile from the sketch but add metallic blue paint and neon rim lighting.
```

#### 🖼️ Input → Output

<div align="center">

**Input**

<img src="assets/official/g-62-apidocs-1.jpg" width="700" alt="Input — official Google example image (G-62)">

**Output**

<img src="assets/official/g-62-apidocs-2.jpg" width="700" alt="Output — official Google example image (G-62)">

</div>

<sub>Image: Input: Rough sketch of a car / Output: Polished photo of a car</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#6-bring-something-to-life) · Prompting guide and strategies › Prompts for editing images › 6. Bring something to life
- **Capability:** General prompting guide — Bring something to life
- **Input images:** 1 (shown above, left)
- **Model:** Nano Banana 3

---

### G-63: Character consistency: profile view of a man

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A studio portrait of this man against white, in profile looking right
```

#### 🖼️ Input → Output

<div align="center">

**Input**

<img src="assets/official/g-63-apidocs-1.jpg" width="700" alt="Input — official Google example image (G-63)">

**Output 1**

<img src="assets/official/g-63-apidocs-2.jpg" width="700" alt="Output 1 — official Google example image (G-63)">

**Output 2**

<img src="assets/official/g-63-apidocs-3.jpg" width="700" alt="Output 2 — official Google example image (G-63)">

</div>

<sub>Image: Input: Original image / Output 1: Man in white glasses looking right / Output 2: Man in white glasses looking forward</sub>

#### 📌 Details

- **Source:** [Gemini API docs — Nano Banana image generation](https://ai.google.dev/gemini-api/docs/image-generation#7-character-consistency-360-view) · Prompting guide and strategies › Prompts for editing images › 7. Character consistency: 360 view
- **Capability:** General prompting guide — Character consistency
- **Input images:** 1 (shown above, left)
- **Model:** Nano Banana 3

---

<a id="cookbook"></a>

### 📍 Google Gemini cookbook — Get Started with Nano Banana (prompt recipes)

Source: [https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb)

The notebook does not save output images, except the Sprites example. Exact duplicates of entries above are skipped and noted on the earlier entry.

### G-64: Siamese cat with mismatched eyes

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Create a photorealistic image of a siamese cat with a green left eye and a blue right one and red patches on his face and a black and pink nose
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Generate images › Basic text-to-image generation
- **Capability:** Basic text-to-image
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-65: Side-scroller forest scene generated directly as 3 layers

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Generate a stylized 16:9 2D side-scroller forest scene directly as 3 separate full-canvas registered layers aligned to the exact same horizon and scale: (1) the distant pastel sunset sky and misty mountain silhouettes as an opaque background, (2) midground pine trees and a wooden bridge isolated on a transparent background, and (3) foreground glowing mushrooms and grass silhouettes along the bottom edge on a transparent background.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Generate images › Multi-layer generation and editable layered SVG › Multi-layer raster generation (PNG layers)
- **Capability:** Multi-layer generation
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-66: Da Vinci-style Monarch butterfly (resolution settings)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Da Vinci style anatomical sketch of a dissected Monarch butterfly on textured parchment with crisp botanical notes in English.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Generate images › Resolution (1K, 2K, 4K, 8K) and aspect ratios
- **Capability:** Resolution 1K–8K
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3
- **Note:** Variant of G-49 (Gemini API docs), wording slightly different

---

### G-67: Alpine cabin: 1K draft, refine, then direct 4K upscale

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt — Turn 1

```text
A cozy alpine A-frame cabin at twilight with warm glowing windows and snow-covered pines, crisp architectural photography.
```

#### 📝 Prompt — Turn 2

```text
Add a gentle trail of chimney smoke and faint aurora light in the sky.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Generate images › Direct upscaling
- **Capability:** Direct upscaling
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-68: Futuristic city inside a glass bottle (thinking levels)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A futuristic city built inside a giant glass bottle floating in space
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Generate images › Thinking levels and grounding with Google Search › Thinking levels
- **Capability:** Thinking levels
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3
- **Note:** Also appears in the Gemini API docs “Controlling thinking levels” section

---

### G-69: Search-grounded 5-day Tokyo weather chart

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Visualize the current weather forecast for the next 5 days in Tokyo as a clean, modern weather chart. Add visual icons for each day.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Generate images › Thinking levels and grounding with Google Search › Grounding with Google Search (Web and Image Search)
- **Capability:** Search grounding
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-70: Scientific illustration of a polychaete worm on coral

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A detailed scientific illustration of a Timarete thelxione polychaete worm resting on coral
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Generate images › Thinking levels and grounding with Google Search › Grounding with Google Search (Web and Image Search)
- **Capability:** Image search grounding
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-71: Toy fox figurine: three-turn conversational edit

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt — Turn 1

```text
Create an image of a plastic toy fox figurine in a kid's bedroom, on the floor next to wooden blocks
```

#### 📝 Prompt — Turn 2

```text
Add a blue planet on the figurine's helmet or hat (add one if needed)
```

#### 📝 Prompt — Turn 3

```text
Move that figurine to a tropical beach at sunset in a wide panoramic shot
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Edit images › Multi-turn conversational editing
- **Capability:** Multi-turn editing
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-72: Einstein infographic in Spanish, then translated to Japanese

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt — Turn 1

```text
Make an infographic explaining Einstein's theory of General Relativity suitable for a 6th grader in Spanish
```

#### 📝 Prompt — Turn 2

```text
Translate this infographic into Japanese, keeping everything else the same
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Edit images › Multi-turn conversational editing › Multilingual text editing and translation
- **Capability:** Multilingual text editing
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-73: Edit a transparent compass: verdigris copper with gold rivets

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Turn the brass into weathered verdigris copper with subtle gold rivets around the bezel. Keep the original silhouette and transparency intact.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Edit images › Multi-turn conversational editing › Edit transparent images without losing alpha
- **Capability:** Transparent image editing
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3
- **Note:** Variant of G-34 (Gemini API docs), wording slightly different

---

### G-74: Toy candy car blending two images

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Create a cute toy candy car combining the style and elements of these two images
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Edit images › Multi-image blending, style, and character consistency
- **Capability:** Multi-image blending
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-75: Marketing photoshoot of items on a wooden table

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Create a marketing photoshoot of these items arranged on a modern minimalist wooden table. Focus on the items and replace backgrounds.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Edit images › Multi-image blending, style, and character consistency
- **Capability:** Multi-image blending
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-76: Hard mask edit: car to vintage red convertible

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Replace the car inside the masked area with a vintage red convertible sports car, matching the scene lighting.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Edit images › Hard mask-based editing
- **Capability:** Hard mask editing
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-77: Extract only the car onto transparency

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Segment and extract only the car onto a transparent background. Keep the car at its original canvas position, scale, lighting, and edge detail. Remove the background and ground shadows.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Understand and extract from images › Object extraction and segmentation
- **Capability:** Object extraction
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-78: Extract 3 candy objects as centered cutouts

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Extract these 3 objects into 3 separate centered transparent RGBA cutouts: (1) the colorful swirl lollipop in its white ceramic holder, (2) the green gummy bear, and (3) the gold-wrapped dark chocolate piece. Remove the wooden table background and loose sugar crumbs.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Understand and extract from images › Object extraction and segmentation
- **Capability:** Object extraction
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-79: Red-box markup: extract the marked object

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Image 1 is the clean original photo. Image 2 draws a red box around the target object. Extract only the object marked inside the red box from Image 1 onto a clean transparent background with zero red outline.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Understand and extract from images › Object extraction and segmentation
- **Capability:** Object extraction
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3
- **Note:** Variant of G-40 (Gemini API docs), wording slightly different

---

### G-80: KYOTO travel poster (source image for decomposition)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A stylized Japanese travel poster in 3:4 aspect ratio showing: a soft pink cherry-blossom sky and distant misty mountains in the background, a bright vermilion torii gate in the midground, a calico cat sitting next to a stone lantern in the lower foreground, and bold cream lettering reading 'KYOTO' at the top.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Understand and extract from images › Decompose an existing photo into transparent layers
- **Capability:** Layer decomposition
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-81: Sprite sheet: 3x3 jumping animation grid

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Sprite sheet of a jumping illustration, 3x3 grid, white background, sequence,
frame-by-frame animation, square aspect ratio.
```

#### 🖼️ Output

<div align="center">
<img src="assets/official/g-81-cookbook-sprite.jpg" width="700" alt="Official Google example image (G-81)">
</div>

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Sprites
- **Capability:** Prompt recipe: sprites
- **Images:** official figure shown above
- **Model:** Nano Banana 3

---

### G-82: Vintage movie poster from a video

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Generate a vintage movie poster inspired by the scenes in this video
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Video-to-image generation
- **Capability:** Prompt recipe: video-to-image
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-83: How to bake macarons (interleaved text and images)

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Show me how to bake macarons with images
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Visual stories (interleaved text and images)
- **Capability:** Prompt recipe: visual story
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-84: Back to the 80s

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Create a photograph of the person in this image as if they were living in the 1980s.
The photograph should capture the distinct fashion, hairstyles, and atmosphere.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Back to the 80s
- **Capability:** Prompt recipe
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-85: Mini-figurine on a desk

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Create a 1/7 scale commercialized figurine of the characters in the picture.
The figurine is placed on a computer desk with a round transparent acrylic base.
Next to the screen is a collectible packaging box with flat illustrations.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Mini-figurine
- **Capability:** Prompt recipe
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-86: Pop Art sticker

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Create a single sticker in the distinct Pop Art style.
The image should feature bold, thick black outlines around all figures and text.
Utilize a limited, flat color palette characteristic of 1960s comic books.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Stickers
- **Capability:** Prompt recipe
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-87: 60s fashion editorial fusion

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Combine everything in these images to create a 60s inspired fashion editorial photoshoot.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Multi-image fusion
- **Capability:** Prompt recipe
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-88: Colorize and restore a photograph

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Restore and colorize this photograph, adding natural, realistic colors and atmospheric lighting.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Colorize and restore images
- **Capability:** Prompt recipe
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-89: Google Map: view from the red arrow

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Show me what you see from the red arrow perspective looking towards the landmark.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Google Map transformation
- **Capability:** Prompt recipe
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-90: Isometric landmark in retro game style

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Take this location and make the landmark an isometric image (building only), in retro game style.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Isometric landmark
- **Capability:** Prompt recipe
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-91: Search-grounded isometric pixel art of Tokyo Skytree

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Search the web for the Tokyo Skytree observation deck and surrounding riverfront,
then generate an isometric detailed pixel art illustration of the landmark.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Search-grounded pixel art
- **Capability:** Prompt recipe
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-92: Sonnets infographic with a banana sonnet

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
Show me an infographic about how sonnets work, using a sonnet about bananas written in it,
along with a lengthy literary analysis of the poem. Good vintage aesthetics.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Text-heavy images
- **Capability:** Prompt recipe
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-93: Broadway theater program

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
A photo of a program for the Broadway show about TCG players on a nice theater seat,
professional and glossy, showing the cover and a page with the stage.
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Theater program
- **Capability:** Prompt recipe
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

### G-94: “This is fine” meme in papier-mâché

![Official](https://img.shields.io/badge/Official-Google%20Example-4285F4)

#### 📝 Prompt

```text
There's a very famous meme about a dog in a room on fire saying 'this is fine'.
Can you create a detailed handcrafted papier-mâché version of this scene?
```

#### 🖼️ Output

_No official output image published for this prompt._

#### 📌 Details

- **Source:** [Google Gemini cookbook — Get Started with Nano Banana](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb) · Prompt recipes and examples › Famous meme restyling
- **Capability:** Prompt recipe
- **Images:** none published (prompt only)
- **Model:** Nano Banana 3

---

## 📖 Community Prompts

_Coming soon._
