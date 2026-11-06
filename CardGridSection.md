# CardGridSection

Use CardGridSection to show related content as a responsive collection. It accepts the same items as CarouselSection, making the presentation easy to change without remapping content.

```svelte
<script lang="ts">
  import { CardGridSection, type CardItem } from '@page-sections/svelte';
  interface Guide extends CardItem { readingMinutes: number }
  const list: Guide[] = [
    { id: 'seeds', title: 'Start from seed', href: '/guides/seeds', readingMinutes: 5 },
    { id: 'soil', title: 'Get to know your soil', href: '/guides/soil', readingMinutes: 8 }
  ];
</script>
<CardGridSection section={{ id: 'guides', title: 'Guides', headline: 'Something to try' }} {list} cardSize="m">
  {#snippet itemContent(item)}<small>{item.readingMinutes} minute read</small>{/snippet}
</CardGridSection>
```

## Props

The component is generic over `T extends CardItem`.

| Prop | Type | Default |
| --- | --- | --- |
| `section` | `SectionDefinition` | Required; all shared section fields supported |
| `list` | `T[]` | Required; empty arrays render an empty collection |
| `cardSize` | `'s'`, `'m'`, `'l'` | m |
| `media` | `Snippet<[T]>` | Optional; replaces each card's default image |
| `itemContent` | `Snippet<[T]>` | Optional; appended after card description |

No general children snippet or card-click callback is supplied. Links belong in `item.href`. The data model is CardGridSectionData with `type: 'cardGrid'`, plus list and optional cardSize. Shared item fields are documented in [Card and Image](https://github.com/LauridBergjohann/page-sections/wiki/Card-and-Image).

## Layout and styling

The grid uses auto-fit columns with minimum widths of 180px (s), 250px (m) and 340px (l), capped at available width. Columns expand to fill their row. `--ps-grid-gap` supplies spacing. Cards grow with text; they are not fixed square slots.

An item with `size: 'l'` spans two cells at container widths of 840px and above. Other per-item sizes do not select independent minimum widths. `itemKey ?? id` keys repeated items, so supply a unique itemKey when the same content identity appears twice.

`--ps-card-min` is the grid minimum-width variable. For m, an ancestor can override its fallback. For s/l the collection assigns the variable locally; overriding those presets requires a targeted CSS rule on the collection, not only an ancestor variable. See the [CSS reference](https://github.com/LauridBergjohann/page-sections/wiki/CSS-Variables-and-Layout-Tokens).

## Accessibility and SSR

Cards are articles with h3 titles. Only a title with href is a link, allowing extra independent controls in itemContent. Maintain a suitable surrounding heading hierarchy. There is no JS-only activation or duplicate fallback tree. Native links and images remain available without JavaScript when the host uses SSR/prerendering.

Related: [CarouselSection](https://github.com/LauridBergjohann/page-sections/wiki/CarouselSection), [Section and ContentGrid](https://github.com/LauridBergjohann/page-sections/wiki/Section-and-ContentGrid).
