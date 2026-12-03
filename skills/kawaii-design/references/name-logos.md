# Character name logos

Use this workflow for character lettering, a requested logo revision or recolor, or a brief for a human designer. Describe the mark as a draft until the user adopts it.

## Read the references

- Record the exact name, script, and smallest expected display width. Include the reading or romanization when it changes the design. Look at the logo beside the character at its intended size.
- Use a preferred version of the user's own logo as the starting artwork. Identify what they like about it, such as a continuous silhouette, a particular letter, or the balance beside the avatar. If they supplied an editable version, carry those shapes forward and make the requested changes there.
- Read the character art for a dominant hue, a deeper edge color, a light surface, and one distinctive accent. A shade can come from a large garment panel, a shadow from the hair or stitching, and an accent from a pin or bell. Check each color beside the avatar. A request for a “VTuber logo” can change the weight, depth, and finish while the character's palette still leads.
- Give each reference a job. The preferred mark can establish the lettering, the character can establish the colors and accessories, and a card or other printed piece can supply the pattern or a small object. Use third-party references for techniques that can be drawn from the subject's own features.

## Draw the name as a silhouette

1. **Draw the characters first.** Check the full name in one color, including counters, gaps, and the spacing between letters at the smallest display size. Compare uncertain kana or kanji shapes to a reliable glyph reference. Check the exact stroke order if it determines which regions get which colors.
2. **Put a motif at a named point in the stroke.** A tail can follow the last rising curve of `ん`, with the ribbon wrapping that curve and enough tail visible past the knot. An ear can shape the top of a stroke. A moon may replace a short mark only if the name still reads. Start with one structural feature and see whether one accessory completes the resemblance.
3. **Keep objects in useful negative space.** A rectangular object tied to the name can give round lettering a different rhythm. Fit it in an existing gap where it is unlikely to read as a kana stroke or fill a counter. Give it the same edge weight as the other accessories, then check it again once the lettering is shrunk.

### From an image draft to SVG

Use an image draft when exploring a new silhouette, when the user prefers that process, or when a raster finish matters. Ask for the exact lettering on an isolated field with clear figure-ground contrast, identify the intended motifs and where they attach, and leave room around the full mark. Compare the resulting glyphs to the exact name. Correct malformed letters, spacing, and joins before using the image as a tracing reference.

Trace the main glyphs and motifs as editable Bézier paths. A trace can get the first contour in place. Redraw corners, counters, and other areas where the trace fights the intended stroke. Look at the curves both enlarged and reduced. Keep raster texture as its own layer if the image provides a surface worth carrying forward.

## Apply color by part

- Name shapes someone will want to recolor, such as a glyph, an independent stroke, an ear lining, a ribbon, or a bell. Give each intentional color region its own fill or stroke. Keep negative spaces in the geometry so they work on any background.
- Keep one silhouette along a continuous stroke. Apply the body and tail colors inside the same outline, or share the same coordinates for paths that meet. Reuse a gradient in SVG user space when several parts should share one light direction. Use different values within the character's color families to make parts legible at a glance.
- Check an outline or sticker edge on the real page surface. Give the strongest accent to a detail that belongs to the character. If bright colors weaken that resemblance, compare a render with the avatar and reduce the saturation or shift the hue toward the actual outfit.

## Put an image texture inside the letters

- Design the texture as a full-bleed swatch using colors from the character or supplied stationery. For image generation, describe the scale and placement of the pattern. For example, cool blue dots on the broad letters, diagonal stripes across a middle glyph, and softly squared shapes on another area. Ask for a flat swatch with clean motif edges. Move or scale it until the details that read best fall inside broad strokes.
- Put the swatch above the editable base fills. Clip the image to the filled silhouettes with `clipPath`. Use a mask when the effect specifically needs graded transparency. Leave the sticker edge and independent accessories outside the clip. When an accessory forms part of a letter, align the texture across the join and check that the ear lining, counter, or other cutout stays clear.
- Check both the geometry and paint layers if a dark hairline appears at a seam. Use a shared letter contour where possible. For separate editable pieces, align the adjoining paths and carry the same image across both in user-space coordinates. A tiny interior overlap can cover antialiasing when it stays inside the intended combined silhouette.
- Keep some base color visible through the image when the swatch flattens the lettering. At the smallest size, a few complete, spaced motifs usually read better than dense detail or a barely visible texture. Export a single-color option when the mark also needs very small or monochrome use.

A minimal example uses the same paths for the base fills and for clipping the texture. The first path winds in opposite directions around the outer contour and the hole. Keep counter contours when exporting the final letters and verify that the clipping rule preserves them.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 64" role="img" aria-labelledby="logo-title">
  <title id="logo-title">Character name</title>
  <defs>
    <path id="letter-one" fill-rule="evenodd" clip-rule="evenodd" d="M12 8H64V56H12Z M28 24V40H48V24Z"/>
    <path id="letter-two" d="M82 8H148V26H104V56H82Z"/>
    <clipPath id="letters-only" clipPathUnits="userSpaceOnUse">
      <use href="#letter-one"/>
      <use href="#letter-two"/>
    </clipPath>
  </defs>
  <use href="#letter-one" fill="#5b79a3"/>
  <use href="#letter-two" fill="#776fa8"/>
  <image href="wordmark-texture.webp" width="160" height="64"
    preserveAspectRatio="xMidYMid slice" clip-path="url(#letters-only)" opacity=".42"/>
</svg>
```

For an SVG served as an HTML `<img>`, embed the optimized raster as a data URI when the browser would otherwise block the SVG's external image subresources. Keep the swatch as a separate project asset when the editor or build pipeline resolves it and the user needs to replace it directly. Size it for the actual display density and verify the delivered file in the consuming browser or editor. Give the page heading the exact name through the image alt text, visible text, or the inline SVG's accessible name.

## Review and show the draft

1. Read the monochrome silhouette at the smallest intended size. Check each changed character against its neighbors for weight, joins, and negative space.
2. Look at the full-color mark beside the avatar on the real background. Check which areas of the outfit the palette recalls, where the pattern begins to disappear, and whether the accessories still read as part of the intended stroke.
3. Open the exported SVG in its final use and confirm that the embedded texture loads, the holes and border stay clear, and the mark has enough clearance at both widths. Check any other background specified in the brief.
4. Put the preview image or a direct preview link first when sharing a draft. Show the full mark at its intended size. Add a close view when a particular join or motif needs feedback.

## Brief for a human designer

Give the user the exact name and intended use, the smallest size, the character art and palette, and the role of each reference. Include the part of a letter where a motif might fit and the parts the user may want to recolor. Share an approved concept or page preview when it communicates the direction, and leave room for the designer to propose the final letterforms.
