# Responsive Layout and Breakpoints

Page Sections distinguishes **viewport width** from **content-container width**. A narrow article in a wide window should still use a narrow content grid. Dimensions are CSS pixels; physical screen size and device pixel ratio do not select a breakpoint.

## Viewport classification and page width

| Width | `resolveViewportLayout` | Default ordinary content width |
| --- | --- | --- |
| <600 | xs | Available width |
| 600–839 | s | Available width |
| 840–1199 | m | Available width |
| 1200–1599 | l | Available width, capped at 1536px |
| 1600–1808 | xl | Parent available width minus 272px, capped at 1536px |
| 1809–2299 | 2xl | Available width, capped at 1536px |
| >=2300 | 3xl | Same ordinary content cap |

These names classify widths; there is no automatic alternate 3xl page composition. The 1536px CSS cap is `--ps-content-max`; overriding it does not change core's numeric cap. The public ResponsiveLayoutInput interface describes width/height/insets but no exported function currently resolves that whole object.

Other implemented thresholds: Navigation moves satellites beside the menu at a 1600px **viewport**; ContentPage sidebar uses 1000px. Image/video text pairs split at a 600px **container**; large grid cards span two cells at 840px container width.

## Content grids

| Unpadded container width | Grid | Columns | Gutter/gap | Heading size / line | Body size / line | Heading gap |
| --- | --- | --- | --- | --- | --- | --- |
| <600 | xs | 4 | 12px | 18 / 28px | 14 / 20px | 8px |
| 600–839 | s | 6 | 16px | 18 / 28px | 14 / 20px | 8px |
| 840–1199 | m | 8 | 16px | 20 / 32px | 14 / 20px | 12px |
| >=1200 | l | 12 | 24px | 24 / 40px | 16 / 24px | 16px |

Section creates a named `ps-content` container, and its inner wrapper supplies one outer gutter on each side. ContentGrid adds only gaps between columns. A container exactly 840px wide selects m before its 32px total horizontal padding is subtracted.

For container width c, column count n and gap g, column width is `max(0, (c - (n + 1) * g) / n)`. A span of s columns occupies `s * columnWidth + (s - 1) * g`, capped by container width. Numeric core resolution caps c at 1536px and normalizes negative/nonfinite input to zero. CSS can exceed the numeric cap if customized or used full-width.

## Explicit responsive blocks

```svelte
<script>
  import { Section, ContentGrid, ContentBlock } from '@page-sections/svelte';
</script>
<Section section={{ id: 'layout', title: 'Layout', headline: 'Main story and related notes', style: { width: '1100px' } }}>
  <ContentGrid>
    <ContentBlock span={{ xs: 4, s: 3, m: 5, l: 8 }}><p>Main story</p></ContentBlock>
    <ContentBlock span={{ xs: 4, s: 3, m: 3, l: 4 }}><p>Related notes</p></ContentBlock>
  </ContentGrid>
</Section>
```

Below 600px the blocks stack as full rows. On s they split evenly; on m and l the first is wider. Omitted spans fill a row; responsive values inherit mobile-first. Oversized values clamp; nonpositive, noninteger and nonfinite values fill a row. ContentBlock also emits client warnings for invalid/clamped values. Visual order follows source order; no dense placement is applied.

## Cards are a separate layout

CardGridSection uses auto-fit minima 180/250/340px for s/m/l, while CarouselSection uses slide bases capped at 220/300/400px and 85% of the track. Their card heights follow content. They do not consume `layoutTokens.cards` or `resolveCardLayout` to set their layout.

`resolveCardLayout` is a separate core utility returning square slots, text heights and a fitted 4:3 media rectangle. See [Core API](https://github.com/LauridBergjohann/page-sections/wiki/Core-API) for its algorithm and [CSS Variables and Layout Tokens](https://github.com/LauridBergjohann/page-sections/wiki/CSS-Variables-and-Layout-Tokens) for every token group.
