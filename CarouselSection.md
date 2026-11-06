# CarouselSection

A native horizontal collection using the same card sizes as CardGridSection. It is progressively enhanced with previous/next buttons and selection callbacks; it does not implement Spatial Elements' virtual scrolling, camera or 3D selection mechanics.

```svelte
<script lang="ts">
  import { CarouselSection, type CardItem } from '@page-sections/svelte';
  const list: CardItem[] = [
    { id: 'one', title: 'First', href: '/one' },
    { id: 'two', title: 'Second', href: '/two' }
  ];
</script>
<CarouselSection section={{ id: 'browse', title: 'Browse', headline: 'Explore the collection' }} {list} cardSize="m" />
```

## Props

Generic over T extends CardItem. Required section: SectionDefinition and list: T[]. Optional cardSize (m), cardVariant (catalog), mediaAspect (3/2; also 4/3 or 1/1), mediaFit (contain for catalog, cover for editorial), textAlign (start), controls (true), previousLabel (Previous cards), nextLabel (Next cards), media(item), itemContent(item), oncardready(parts), initialItemKey and onselectionchange(key).

`initialItemKey` is applied once after mount, matching itemKey ?? id. onselectionchange reports the occurrence nearest the leading edge after a native scrollend; duplicate content identities require unique occurrence keys. Initial placement and callback are enhancements; SSR starts at the first item. oncardready has the same lifecycle as [Card](Card-and-Image).

## Layout and interaction

Each slide takes the canonical S/M/L column span, with the same container width, outer gutters and gap as CardGridSection. Slides share equal heights. Catalog cards use the selected media ratio plus independent title space and a collection-wide eyebrow row. S/M titles have two lines, L three; S hides eyebrows. Contained media has an 8px inset; cover fills the frame. Editorial mode grows with content. The previous arbitrary pixel width caps and ps-carousel-card-width override were removed.

The focusable native region supports touch, wheel/trackpad and keyboard scrolling without JavaScript. CSS scroll snapping aligns cards to the leading edge. Controls appear only after mount, when enabled and the collection has more than one item. Each moves by 85% of the track; reduced motion disables smooth scrolling. RTL reverses scrolling direction and selection-edge calculations.

## Accessibility and SSR

Supply translated region and button labels. The component is a scrollable collection, not a live slideshow; there is no autoplay or live announcement. Cards inherit their heading level and keep native links in server HTML.

Related: [CardGridSection](CardGridSection), [Core API](Core-API), [Migration](Migrating-to-0.2).
