# Portfolio

The bilingual (Arabic and English) portfolio of Ebrahim Alesayi, software engineer.
One HTML file, no build step, no dependencies.

Live: <https://ealesayi.github.io/portfolio-manifest/>

## What it is

An index of projects, one row each. A row opens in place to show what the project
does, the client, the live link, a screenshot and, where there is one, the modules
of the admin system behind it.

## How it is put together

**One inner edge.** The project table sets a vertical line, and the content of every
other section hangs from the same line. It is defined once, as `--side`.

**A shared column grid.** `.sheet` defines the columns and every row inherits them
through `grid-template-columns: subgrid`, so the rows align in both directions.

**Scales.** Spacing and type come from two sets of custom properties,
`--s0` to `--s8` and `--t1` to `--t8`.

**One typeface for both scripts.** Readex Pro, on its variable weight axis.

**Bilingual at runtime.** An `i18n` dictionary and `data-i18n` attributes. The script
sets `dir`, `lang`, the title and every string. Language and theme are remembered in
`localStorage`.

**Contrast.** All text meets WCAG AA (4.5:1) in the dark and light themes.

## Motion

- The intro rises line by line on load. The text is split only while it moves, then
  goes back to plain text.
- Pointing at a row thickens its name on the variable weight axis and shows a small
  preview of the project beside its status.

All of it is off under `prefers-reduced-motion`; the pointer effects are off on touch.

## Running it

```bash
python3 -m http.server 8821
```

Then open <http://127.0.0.1:8821/>.
