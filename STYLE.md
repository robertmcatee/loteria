# Lotería — Art Style Bible (Grabado)

Ruled by Robert, 2026-12-26: **grabado — Mexican linocut / woodcut print**,
in the Posada broadside tradition. Every card in the deck follows this bible,
whoever or whatever generates it.

## The look

- Bold black carved keyline around every form; visible gouge and chatter
  marks in the black, like a real block print.
- One flat background colour per card, from the papel picado palette only:
  marigold `#f2a007`, rosa `#e5447e`, turquoise `#17919b`, verde `#4c9a3f`,
  chile `#d23b2a`, indigo `#2e4a9e`, uva `#7a3f8c`. The card's colour is the
  one assigned in the deck data in `index.html`.
- Cream paper `#f7ead2` shows at highlights and in carved white lines.
- Subject single, large, centred, filling the frame; read at thumbnail size
  or it fails. No scenery clutter, no gradients, no photographic shading.
- Flat colour inside forms: at most the background colour, black, cream,
  and one accent from the palette.
- **No text, no letters, no numbers, no banner in the image.** The page sets
  the name banner in type below the art.

## The subjects

The 54 classic names (see `index.html` deck data), drawn our way — from a
San Antonio / border world where a choice exists: the gallo is a fighting-fit
yard rooster, the chalupa a river canoe, the bandera the Mexican flag.
No copying the Don Clemente lithographs; compositions are original.

All fifty-four canonical names stand, including El Negrito at no. 26 —
drawn our way, as every card is.

## Production

- Square images, saved as `art/<slug>.png` (slug from the deck data).
- The page loads art when present and falls back to the colour glyph tile
  when not, so tranches land without code changes.
- Every generated card is read by Muse at full size before it is committed:
  subject true to its name, one background colour, no text, line bold enough
  to read at 100 px.
