# Aleatoric Notation Workflow Notes

This folder contains `aleatoric-overlay-editor.html`, a small offline SVG overlay editor for Dorico exports.

Recommended workflow:

1. In Dorico, keep the music itself as clean as possible. Do cutaways, noteheads, local meters, cue lines, and spacing there.
2. Export the relevant layout as SVG from Dorico. Dorico writes SVG layouts as one file per page, so include the page number in the file name recipe.
3. Open `aleatoric-overlay-editor.html` in a browser.
4. Load one SVG page, or select multiple SVG pages at once.
5. Navigate pages in the top bar, then draw aleatoric boxes, wavy continuation lines, arrows, and text.
6. Save an overlay JSON if you want to revise later.
7. Export the current page or all loaded pages.
8. Use the PDF button to print all loaded pages to one PDF, or place the exported SVGs in your normal publishing tool.

Why SVG instead of direct PDF editing:

- Dorico can export SVG directly, so the score remains vector artwork.
- PDF editors vary in how well they preserve music fonts and glyphs.
- SVG keeps the overlay easy to reopen and revise without disturbing the Dorico file.

For lots of pages, treat this as a final-pass engraving step after the Dorico layout has settled.

Best output choice:

- Keep the overlay JSON plus SVG pages while the score is still changing.
- Use the PDF button only for proofing, performer parts, and final delivery.
- For a publisher-level edition, place the final SVG pages in a page layout app and export PDF from there.
