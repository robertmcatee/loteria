# Lotería — Design Specification

Live at https://robertmcatee.net/loteria/ · Repo: `robertmcatee/loteria` ·
One static `index.html`, no build step; GitHub Pages serves the repo root.
Deck art specification is separate: see `STYLE.md` (Talavera art bible).

## Register

Games — its own colours, no estate ribbon (ruled 2026-12-27; the ribbon was
removed in commit `7536d93`). Heritage dialect on the page: papel picado.

## Colours (tokens in `:root`, `index.html`)

| Token | Value | Use |
|---|---|---|
| `--paper` | `#f7ead2` | Page ground |
| `--paper2` | `#fff8e8` | Panel ground, secondary buttons |
| `--ink` | `#26201a` | Text, all borders, hard shadows |
| `--muted` | `#6f6152` | Secondary text |
| `--rosa` | `#e5447e` | Papel picado / palette rotation |
| `--turq` | `#17919b` | Papel picado / palette rotation |
| `--mari` | `#f2a007` | Panel tags, gold buttons, caller-card ground |
| `--verde` | `#4c9a3f` | Win outline, "mine" history outline |
| `--indigo` | `#2e4a9e` | Links; palette rotation |
| `--chile` | `#d23b2a` | The Í in the title; palette rotation |
| `--uva` | `#7a3f8c` | Papel picado / palette rotation |
| `--shadow` | `5px 5px 0 var(--ink)` | Panel hard shadow |

Per-card colours cycle through the JS `PALETTE` array:
`#f2a007, #e5447e, #17919b, #4c9a3f, #d23b2a, #2e4a9e, #7a3f8c` — set as the
inline background of the caller art, tabla cells, history chips, rival cells,
and deck cells. Status tints are literal: good `#dff0d2`, bad `#f9dcd4`,
marked rival `#eee2c8`, card white `#fff`.

## Fonts (self-hosted, local `@font-face` in `index.html`)

- **Fraunces** (`fonts/fraunces.woff2`, variable 100–900) — display:
  `h1/h2/h3`, caller name and number, tabla and deck card names.
- **Inter** (`fonts/inter.woff2`, variable 100–900) — body text
  (`Inter, system-ui, sans-serif`) and the English gloss under tabla names.
- **Tobacco Serif** — declared (see Kit status) but used by no
  `font-family` rule on the page.

## Load-bearing layout rules (as coded)

- `.wrap`: max-width 1120px, centred, padding `0 16px 56px`.
- Papel picado strip: flex row of 64×44px inline SVGs generated in JS,
  colours cycling the six papel colours, drop-shadow `2px 3px 0 rgba(38,32,26,.25)`.
- Hero: centred; `h1` at `clamp(52px, 9vw, 96px)`, weight 900, Fraunces.
- Game grid: `340px 1fr`, gap 18px; collapses to one column at ≤880px.
- Panels: 2.5px solid `--ink` border on `--paper2`, `box-shadow: var(--shadow)`;
  panel header carries a `--mari` tag chip.
- Caller card: max-width 240px, 3px ink border, 4px hard shadow, square art.
- Tabla: 4-column grid, gap 8px (5px at ≤560px), `container-type: inline-size`;
  card names sized in container units (`clamp(7px, 2.3cqw, 12.5px)`) so the
  longest names fit the cell. Marked cells show the bean overlay and dim the
  art to opacity .55; a winning pattern gets a 4px `--verde` inset outline.
- Buttons: 2px ink border, 44px minimum height, hard shadow that collapses
  on `:active` with a 2px translate.
- Deck grid: `repeat(auto-fill, minmax(104px, 1fr))`; called cards grey out
  (opacity .38, grayscale .5).
- Footer: plain two-span flex row over a 3px ink top border — not the
  estate grouped footer.

## Kit status

- No estate kit: the page links neither
  `https://robertmcatee.net/assets/estate/estate.css` nor `estate.js`
  (verified in the local code and in the live HTML, 2027-01-01). Correct
  for the Games register: no ribbon, no grouped footer, no `.mc`.
- **Local copy found (dead):** a local `@font-face` for Tobacco Serif
  (`fonts/tobacco-serif-regular.otf`, Regular 400 only) duplicates a kit
  block. No rule on the page sets Tobacco Serif, so the face never renders;
  it is a leftover, not a working copy.
- **Stale comment:** the CSS comment `/* livery ribbon — the estate
  standard, as on The Log and the Shelf */` sits directly above the papel
  picado rules. No ribbon markup or styles exist on the page; the comment
  is a leftover from the removed ribbon.

## Dark mode

None. `<meta name="color-scheme" content="light">`; no
`prefers-color-scheme` rules anywhere in the page.

## Contradiction with the art bible

`STYLE.md` rules a glazed white tile ground for every card with "no
coloured background fields." The page code sets a rotating palette colour
as the background field behind every card's art and glyph (caller, tabla,
rival, deck, history). The code is what ships; the bible and the page
disagree on this point.

---

Design changes are made in this file first, then in code.
