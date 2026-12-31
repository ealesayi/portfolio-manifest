# Portfolio — manifest

A bilingual (Arabic / English) portfolio for Ebrahim Alesayi, software engineer.
One HTML file, no build step, no dependencies, deployed as static files.

## What it is

Not a gallery of cards. A typeset index of thirteen shipped systems: one row each,
expanding in place to show the scope, the stack, the live domain, a screenshot, and
— for the five that have one — the admin modules behind the storefront.

## How it is put together

**One file.** `index.html` carries the markup, the styles and the script. Nothing is
compiled, so the file you read is the file the browser runs.

**Two scales, nothing by eye.** Every padding, margin, gap and font size resolves to
one of nine spacing steps (`--s0`…`--s8`) or eight type steps (`--t1`…`--t8`). No raw
`rem` value survives outside those scales.

**One typeface for both scripts.** Readex Pro, loaded on its variable weight axis
(`wght@200..700`), covers Arabic and Latin as a matched pair, so a project name renders
in the same face whichever language is on.

**A shared column grid.** `.sheet` defines the columns once; every row inherits them
through `grid-template-columns: subgrid`. Each column is sized to the longest text in
any row rather than to a fraction of the container, so the thirteen rows align exactly
and re-measure themselves when the language changes.

**Bilingual at runtime.** A single `i18n` dictionary and `data-i18n` attributes; the
script sets `dir`, `lang`, the document title and every string. Language and theme
persist in `localStorage`.

## Motion

Three pieces, all answering something the reader does or sees once:

- The headline rises line by line on load. Lines are found by measuring where the
  browser actually broke the text, so the split is correct in RTL and LTR and is
  recomputed on resize and on a language change.
- Pointing at a row thickens its name continuously on the variable weight axis.
- Pointing at a row settles its screenshot into the empty fifth column. The position
  is read from the live gap between the stack and the status, so it follows the grid
  in both directions with no hard-coded measurements.

All three are disabled under `prefers-reduced-motion`, and the last two under
`hover: none`.

## Layout

| width | behaviour |
|---|---|
| > 860px | five aligned columns via subgrid, screenshot preview in the empty column |
| ≤ 860px | the table shape is dropped: name at full measure, stack and status share a closing line |

## Running it

Any static server will do:

```bash
python3 -m http.server 8821
```

Then open <http://127.0.0.1:8821/>.

## Deploying

Static hosting, no build command, publish directory is the repository root.
`_redirects` is a Netlify redirect table; it is inert elsewhere.
