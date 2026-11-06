# CarouselSection

Use CarouselSection for a horizontally browsable collection. Its baseline is a native scrolling region, with CSS scroll snap rather than a JavaScript carousel engine.

```svelte
<script>
  import { CarouselSection } from '@page-sections/svelte';
</script>
<CarouselSection section={{ id: 'seasons', title: 'Seasonal guides', headline: 'Explore the year' }}
  list={[
    { id: 'spring', title: 'Spring planting', href: '/spring' },
    { id: 'summer', title: 'Summer care', href: '/summer' },
    { id: 'autumn', title: 'Autumn harvest', href: '/autumn' }
  ]} cardSize="m" previousLabel="Previous guides" nextLabel="More guides" />
```

## Props

The component is generic over `T extends CardItem`.

| Prop | Type | Default |
| --- | --- | --- |
| `section` | `SectionDefinition` | Required |
| `list` | `T[]` | Required |
| `cardSize` | `'s'`, `'m'`, `'l'` | m |
| `controls` | `boolean` | true |
| `previousLabel` | `string` | Previous cards |
| `nextLabel` | `string` | Next cards |
| `media` | `Snippet<[T]>` | Optional replacement media |
| `itemContent` | `Snippet<[T]>` | Optional additional card content |

All common section configuration is available. The serializable CarouselSectionData model has `type: 'carousel'`, list, optional cardSize and controls; custom button labels and snippets are declarative props, not model fields. Per-item `size` does not change carousel slide widths.

## Layout and interaction

Slide basis is the smaller of 85% of the track and 220px (s), 300px (m) or 400px (l). `--ps-carousel-card-width` controls this width; s/l assign it locally, while m uses an inherited value or its fallback. Gap follows `--ps-grid-gap`.

The track has horizontal overflow, mandatory x-axis scroll snap, start-aligned slides, a focusable region and the section title as its label. Touch and trackpad scrolling, native keyboard scrolling while the track has focus, and title links work without application JavaScript. Tab can still reach each link. There are no active-index, pagination, autoplay, loop or slide-change APIs.

Controls render only after mount, when enabled and more than one item exists. Each click scrolls 85% of the track width, with RTL direction respected. Reduced-motion preferences switch smooth scrolling to an immediate movement. Buttons stay present at the ends; they do not expose disabled endpoint states.

## SSR and accessibility

SSR produces the same cards and native scrolling region, without inert arrow buttons. Provide translated labels where needed. It is a scrollable content collection, not an ARIA live slideshow; there are no slide-change announcements. Keep media dimensions stable and maintain suitable heading levels for the cards' h3 titles.

Related: [CardGridSection](https://github.com/LauridBergjohann/page-sections/wiki/CardGridSection), [Card and Image](https://github.com/LauridBergjohann/page-sections/wiki/Card-and-Image), [SSR and Progressive Enhancement](https://github.com/LauridBergjohann/page-sections/wiki/SSR-and-Progressive-Enhancement).
