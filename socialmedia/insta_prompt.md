Make an Instagram carousel of at most 5 slides from this project's manual-kit manual. Only the PNGs matter: don't add scripts or files to the git repo. Put the build script and the output in your scratchpad, and give me the full path to the output folder.

## 1. Find the source material
- The manual lives in `doc/manual/` (find it if it's somewhere else). Read its `CLAUDE.md` and `kit/CLAUDE.md` for the house style and what the project covers.
- Page previews: `doc/manual/.cache/preview/pNN.png`. Make a contact sheet of every page (6 across, labelled) and look at it.
- High-res source: the built PDF (`*.pdf` in `doc/manual/`, not `.cache/check.pdf`). Render chosen pages at 300 dpi with PyMuPDF. Check that PDF page numbers match the preview numbers.
- Renders: `doc/manual/.cache/raw/*.png` (RGBA, transparent background). Prefer these over page crops for hardware shots.
- Fonts: `doc/manual/kit/fonts/` (variable fonts; use `set_variation_by_name`). Space Grotesk Bold/Medium for headings and labels, Inter Regular for body text.

## 2. Pick the slides
Choose up to 5 pages that tell the story in order: what it is → how it works → the hardware → what the user sees or uses → results or proof. Prefer pages with one strong visual and figures that read at a small size. Skip dense text, reference tables and near-duplicates. Before building anything, show me the shortlist in a table (page, why), then go ahead.

## 3. Slide design (1080 × 1350, 4:5)
- Background deep #0e1418, accent #17b26a, white text, grey #96a2a8 for secondary text, tiles #1a242a, light cards #ffffff or stage #f3f5f4. Use only the manual's palette.
- Margins 70 px. Header row: "<BRAND>" bold plus "PROJECT" in grey on the left, "n / N" on the right, a thin rule under it. Footer: the repo URL in small grey text, but only if the URL is already public (for example, printed on the board or in the README).
- Headline 78 px Space Grotesk Bold, with the second phrase in the accent colour, like the manual's `h2` + `.k`. On the cover, the brand name at about 150 px with the accent colour on the part the manual colours.
- Subline: one or two plain sentences, Inter 32 px in grey. Use facts and numbers taken from the manual only. Never invent figures.
- Visual: crop only the key figure from the 300 dpi page (no body text, boxes, headers or thumb tabs) and set it on a rounded white or stage card. Or redraw key figures as tiles: value in Space Grotesk, unit in accent, label underneath, and the headline tile filled with the accent colour. Fill the space below the text and centre the content vertically. Don't leave a large empty band.
- Simplify: if labels in a crop would be under about 18 px tall on the slide, use a clean render and add a few large labels or chips of your own instead.

## 4. Known pitfalls
- Text wrapping: split on `" "`, not `split()`, so non-breaking spaces (`250\u00a0ms`) keep numbers and units together.
- Transparent renders: trim to the bbox of alpha > 40 (the full bbox includes a huge faint shadow). Pad that crop by about 120 px of transparent space, then feather the alpha edges (Gaussian-blurred mask) so the shadow doesn't end in a visible rectangle and the board's edges and pins aren't faded.
- Side-by-side images of different heights: centre each one in a shared box so labels underneath line up.
- Chart crops: include the axis tick labels and axis titles. Check the bottom edge isn't clipped. Leave out the figure caption.
- Find crop boxes as fractions of the page, using a 10% grid overlay on the hi-res render.

## 5. Check before handing over
Make a contact sheet of all slides, then open the cover and every chart or diagram slide at full size. Check for clipping, bad line breaks, faint edges, misalignment, unreadable text and empty space, and fix anything you find. Finish with a table of file → caption → what's on it, plus a note on what you simplified and why.