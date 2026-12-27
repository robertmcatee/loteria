# Lotería

A Mexican lotería game in the house style, live at https://robertmcatee.net/loteria/

One static `index.html` — no build step, no framework. GitHub Pages serves the
repo root directly.

## The deck

Fifty-four cards: the classic names (so this deck plays with any other), the
house's own riddling calls, and artwork drawn for this house. Card art lives in
`art/<slug>.png`; the page loads it when present and falls back to the card's
glyph tile when not, so art can land in tranches without touching the game.

One name is the house's own: **El Bailador** (the dancer) stands at no. 26,
where the traditional deck carries a name that has aged badly.

## Play

- The caller (el cantador) sings cards one at a time, or on auto-call.
- Tap your tabla to lay a bean — only on cards already called.
- Patterns: line, four corners, centre four, or full tabla.
- The rival tabla marks itself as cards fall. Beat it, then shout ¡Lotería! —
  the game checks every bean before it pays.
