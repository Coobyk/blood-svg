# blood-svg

A small, fast SVG rasterizer written in [Blood](https://blood-lang.org).

- Parses `<path>`, `<circle>`, `<rect>`, `<g>` with style inheritance
  (`fill`, `stroke`, `fill-rule`, `stroke-width`, `stroke-linecap`, `stroke-linejoin`).
- Supports path commands M/m, L/l, H/h, V/v, C/c, S/s, Q/q, T/t, A/a, Z/z.
- 4x vertical sub-sample scanline fill with exact horizontal coverage, even-odd and
  non-zero winding, alpha compositing.

```blood
let r = bsvg.rasterize(svg_text, 100u64, 100u64)   // RGBA8
let p = bsvg.rasterize_padded(svg_text, 64u64, 64u64, 7u64)
```

CLI: `blood run bsvg.tool -- piece.svg 100 100 > out.ppm`
