# Theme analysis — Cyber Angel · Pastel Goth · Pixel Dream

Code review only, no screenshots (no Chrome available). Dated 2026-12-11.

## 1. Text contrast (WCAG AA = 4.5:1)

Most text is 9–11.5px, so it needs full 4.5:1.

| Token | Cyber | Pastel | Pixel |
|---|---|---|---|
| `ailes` | 10–18 ✅ | 11–18 ✅ | 9–10 ✅ |
| `argent` | 6–11 ✅ | 6–10 ✅ | **3.7–4.1 ❌** |
| `ardoise` | 4.2 on tiles ⚠️ | **3.6–4.3 ❌** panels/tiles | **3.5–3.8 ❌** |
| `cyan` (accent) | ✅ | ✅ | **3.1–3.4 ❌** |
| `glace` | ✅ | ✅ | **2.8–3.1 ❌** |
| `rose` (Stockage, Mannequin, Board) | ✅ | ✅ | **1.8 ❌** |
| `glitch` | 3.2 on tiles ⚠️ | 3.9 on tiles ⚠️ | 3.6–4 ❌ |

- [ ] Darken Pixel `argent`, `ardoise`, `cyan`, `glace`, `rose` in `src/index.css` (the "for contrast" comments there are wrong).
- [ ] Darken / lighten Pastel `ardoise` (try ~#b4a2c2).

## 2. Hard-coded Cyber colours

- [ ] Violet glow `rgb(143 140 255)` → use `--color-glow`:
  `src/components/NewCosplayDialog.tsx:45`, `src/pages/ciel/Sky.tsx:238`, `src/pages/cosplay/Mannequin.tsx:290`, `src/pages/taches/Board.tsx:159`
- [ ] Star fill `#f2f6ff` vanishes on Pixel's light ground: `src/pages/ciel/Sky.tsx:151`, `:181`
- [ ] `fx/starfield-page.svg` / `fx/starfield-banner.svg` (white/ice/cyan dots) used in every theme by `Banner.tsx` and `BootScreen.tsx`: invisible on Pixel, off-palette on Pastel.

## 3. Type scale

- [ ] 26 distinct `text-[Npx]` sizes, mostly 9–11.5px, sidebar labels 8–8.5px. Cut to ~5 steps (10 / 12 / 14 / 24 / 34).
- [ ] `font-serif` becomes blackletter (Pastel) or pixel (Pixel): check small uses like the 11px Greek letters in the sky.

## Already good

Token-based theming (most fixes are one value), Pastel drops scanlines/static/glitch on purpose, Pixel uses dark scanlines, focus rings, reduced motion, labelled fields, per-theme icons and series colours.
