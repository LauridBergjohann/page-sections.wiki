# CSS Variables and Layout Tokens

CSS variables customize presentation; `layoutTokens` supplies canonical numeric values for core calculations and generated grid CSS. Changing CSS does not mutate the token object. This page distinguishes public theme controls, generated layout variables and implementation details.

## Theme and component variables

| Variable | Default | Use |
| --- | --- | --- |
| `--ps-background` | #f6f7f9 | Page/navigation background |
| `--ps-ink` | #172330 | Main text |
| `--ps-body` | #465564 | Supporting text |
| `--ps-accent` | #125cb0 | Links, focus and accents |
| `--ps-section-standard` | #fff | Standard surface |
| `--ps-section-muted` | #e8edf3 | Muted surface |
| `--ps-radius` | 18px | Surface/media/control rounding |
| `--ps-font-family` | system-ui, sans-serif | Shared typography |
| `--ps-content-max` | 1536px | Content/menu maximum width |
| `--ps-narrow-max` | 780px | Narrow sections |
| `--ps-border` | color-mix(in srgb, var(--ps-ink) 18%, transparent) | Borders |
| `--ps-scroll-offset` | 1rem fallback | Section anchor scroll margin |
| `--ps-section-width` | 100% fallback | Section width, also assigned by section.style.width |
| `--ps-card-min` | 250px fallback | Card-grid minimum; s assigns 180px, l assigns 340px |
| `--ps-carousel-card-width` | 300px fallback | Slide width cap; s assigns 220px, l assigns 400px |

Dark mode (`[data-ps-theme='dark']`) assigns background #151d27, ink #f2f5fa, body #bdcbdc, accent #91baff, standard #202d3b and muted #28384a. Other variables retain their values. The border is defined on :root; do not assume it is recomputed from every descendant ink override. Set border explicitly when adapting a palette if needed.

S/l card sizing variables are assigned on the collection itself. An ancestor override works with the m fallback; for s/l, target the collection with a more specific host rule. These internal collection selectors are not separate component props.

## Generated grid variables

The `.ps-grid-scope` class resolves the active size. For each size `xs`, `s`, `m`, `l`, the override inputs are:

| Input pattern | Resolved variable | Units |
| --- | --- | --- |
| `--ps-{size}-columns` | `--ps-grid-columns` | Unitless integer |
| `--ps-{size}-gap` | `--ps-grid-gap` | Length |
| `--ps-{size}-headline-size` | `--ps-grid-headline-size` | Length |
| `--ps-{size}-headline-line-height` | `--ps-grid-headline-line-height` | Length |
| `--ps-{size}-body-size` | `--ps-grid-body-size` | Length |
| `--ps-{size}-body-line-height` | `--ps-grid-body-line-height` | Length |
| `--ps-{size}-headline-gap` | `--ps-grid-headline-gap` | Length |

Example: `--ps-m-gap: 20px`. Default values for every size:

| Grid | minWidth | columns | gap | headlineSize | headlineLineHeight | bodySize | bodyLineHeight | headlineGap |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| xs | 0 | 4 | 12 | 18 | 28 | 14 | 20 | 8 |
| s | 600 | 6 | 16 | 18 | 28 | 14 | 20 | 8 |
| m | 840 | 8 | 16 | 20 | 32 | 14 | 20 | 12 |
| l | 1200 | 12 | 24 | 24 | 40 | 16 | 24 | 16 |

All dimensional values in the JSON table are CSS pixels. Column overrides exist in CSS but ContentBlock still clamps against the canonical column counts. Changing counts alone can misalign spans; treat that as a coordinated layout change, not an ordinary theme override.

## Internal resolved variables

ContentBlock writes `--ps-content-block-span-xs`, `--ps-content-block-span-s`, `--ps-content-block-span-m`, `--ps-content-block-span-l`; container rules select `--ps-content-block-span`. Configure the span prop instead of overriding these.

SectionSurfaceGroup writes `--ps-section-top-radius` and `--ps-section-bottom-radius`, using var(--ps-radius) or 0px. Ungrouped surfaces default to 0px. Image uses private `--image-ratio` and `--image-fit` variables; configure ImageData instead.

## Complete numeric token groups

`layoutTokens` is exported from core; no JSON deep import is required. The groups below describe its entire structure. Treat it as canonical read-only configuration in application code; there is no reactive theme API for mutating it.

| Group | Values and consumers |
| --- | --- |
| `contentMax` | 1536; numeric content cap and generated CSS default |
| `layoutMinWidths` | xs=0, s=600, m=840, l=1200, xl=1600, 2xl=1809, 3xl=2300; viewport classification and selected CSS rules |
| `grid` | Four rows in the complete table above; numeric grid and generated CSS |
| `xlContentInset` | 136; each side's generated inset between xl and 2xl |
| `cardTextInset` | inline=4, block=2; block is used by resolveCardLayout, inline is metadata |
| `menu` | height=66, wideHeight=64, wideTop=16, scrollThreshold=112; reference header dimensions; scrollThreshold is not consumed by Navigation |
| `satellite` | width=80, height=40, inset=28, top=28; reference minimum dimensions and positions |

`cards` contains:

| Size | span | titleSize | titleWeight | eyebrowSize | eyebrowWeight | lineHeight | rows | gridSSpan |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| s | 1 | 9 | 500 | 0 | 400 | 18 | 1 | Absent |
| m | 2 | 12 | 500 | 10 | 400 | 20 | 2 | Absent |
| l | 4 | 18 | 500 | 14 | 400 | 24 | 3 | 3 |

These feed resolveCardLayout, not the flexible Svelte Card styles. `breadcrumb` contains:

| Viewport size | fontSize | height |
| --- | --- | --- |
| xs | 10 | 24 |
| s | 10 | 24 |
| m | 12 | 30 |
| l | 14 | 40 |
| xl | 14 | 40 |
| 2xl | 14 | 40 |
| 3xl | 14 | 40 |

Breadcrumb tokens are exported metadata. The actual Breadcrumbs component uses 0.875rem text and natural wrapping height. Navigation CSS follows the reference header dimensions and satellite positions, with minimum sizes that can grow to fit content. These are not reactive numeric-token overrides. Refer to component pages for their actual behavior.

```ts
import { layoutTokens } from '@page-sections/core';
console.log(layoutTokens.grid.m.columns, layoutTokens.grid.m.gap); // 8, 16
```

Related: [Themes and Styling](https://github.com/LauridBergjohann/page-sections/wiki/Themes-and-Styling), [Responsive Layout and Breakpoints](https://github.com/LauridBergjohann/page-sections/wiki/Responsive-Layout-and-Breakpoints), [Core API](https://github.com/LauridBergjohann/page-sections/wiki/Core-API).
