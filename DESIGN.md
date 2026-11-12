# DESIGN.md — puditc.github.io (Poster Grid)

Source of truth: `site/poster.css` (`:root` and `[data-theme=dark]`). Some pages add a page-level `<style>` block; the same rules apply there.

## Colour tokens

| Token | Light | Dark | Notes |
|---|---|---|---|
| `--paper` | `#fbfaf8` | `#0c0c0d` | background |
| `--ink` | `#0c0c0c` | `#f6f5f2` | text, rules, filled buttons |
| `--graph` | `#5c6068` | `#9aa1ab` | hover / accent grey |
| `--mute` | `#666663` | `#95958f` | secondary text (5.4:1 on paper, 4.6:1 on `--tint`) |
| `--faint` | `#686865` | `#85857f` | labels and meta (5.4:1 on paper, 4.6:1 on `--tint`; 5.3:1 on dark paper) |
| `--rule` | 13% ink | 16% ink | grid lines and borders (never text) |
| `--tint` | `#e8e9ea` | `#191a1c` | hover rows, code background |

**Rule: every text token is at least 4.5:1 on both `--paper` and `--tint`, in both themes.** The giant ghost numerals (`.ix`)
use `--rule` on purpose and are `aria-hidden="true"`; the outlined display title uses a stroke, not a fill.
In dark mode `.band h2 em` is `#5c6068` because the band is light.

## Type

- Sans: "Helvetica Neue", Helvetica, Arial, Liberation Sans. Mono: Space Mono (labels, nav, buttons).
- Body 16px, line-height 1.45. Poster titles are weight 700, uppercase, line-height .78, tracking -.055em, sized with `clamp()`.
- **Minimum font size 11px (`.6875rem`).** Every label, meta line, table header and tag uses `rem`, never `px`. Nothing smaller than `.6875rem`.
- Mono labels are uppercase with tracking .04 to .12em.

## Shape

- Radius **0** everywhere. Structure comes from 1px rules (`--rule`) and 2px ink rules under section heads.
- 12-column grid, gap `clamp(12px, 1.6vw, 24px)`, fixed 12-line overlay (`.grid-ov`) hidden at 680px and below. Max width 1560px.
- Buttons: ink-filled `.btn-c` (min-height 44px, mono 12px caps) and outlined `.tgl` theme toggle. `:hover` inverts, `:active` shifts to `--graph` and moves down 1px.

## Navigation and accessibility

- `.top nav` is always visible. At 680px and below it wraps to its own full-width row under the label and theme toggle (no JS, no hidden links); links have 6px vertical padding.
- Skip link `body > a.skip` is the first element on every page (target `#main` = the poster header). Visible on focus.
- `a:focus-visible` and `button:focus-visible`: 2px ink outline, 3px offset.
- Reduced motion is honoured (`prefers-reduced-motion`).
- Pages must not overflow at 320px with `html { font-size: 200% }`. Long strings use `overflow-wrap: anywhere`; wide tables sit in `.tw { overflow-x: auto }`.
- `site/404.html` uses absolute asset paths (`/poster.css`) so it renders at any URL depth on GitHub Pages.
