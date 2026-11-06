# CardGridSection

Use a catalog for compact collections and editorial cards for longer website content. Both use the same container-based ContentGrid.

```svelte
<script lang="ts">
  import { CardGridSection, type CardItem } from '@page-sections/svelte';
  const list: CardItem[] = [{ id: 'project', title: 'A first project', description: 'Room for a complete description.',
    footer: 'Design and development', actions: [{ label: 'Explore', href: '/projects/first', variant: 'primary' }] }];
</script>
<CardGridSection section={{ id: 'projects', title: 'Projects', headline: 'Selected work' }}
  {list} cardVariant="editorial" itemSpan={{ xs: 4, s: 3, m: 4, l: 4 }} />
```

## Props

Generic over `T extends CardItem`.

| Prop | Type | Default |
| --- | --- | --- |
| `section` | `SectionDefinition` | Required |
| `list` | `T[]` | Required; unique itemKey ?? id per occurrence |
| `cardSize` | s/m/l | m; uniform catalog size |
| `cardVariant` | catalog/editorial | catalog |
| `mediaAspect` | `CardMediaAspect`: 3/2, 4/3, 1/1 | 3/2; uniform media frame |
| `mediaFit` | `CardMediaFit`: contain/cover | contain for catalog, cover for editorial |
| `itemSpan` | `ContentSpan` | xs=4, s=3, m=4, l=4; editorial only |
| `textAlign` | start/center | start |
| `media`, `surface` | `Snippet<[T]>` | Optional replacements for card parts |
| `itemContent` | `Snippet<[T]>` | Extra editorial copy |
| `card` | `Snippet<[T, { cardSize: CardSize; variant: CardVariant; textAlign: 'start' \| 'center'; mediaAspect: CardMediaAspect; mediaFit: CardMediaFit; reserveEyebrow: boolean }]>` | Optional complete card replacement |
| `oncardready` | `(parts: CardElements<T>) => void \| (() => void)` | Attachment/cleanup hook for default Card |

A complete card replacement owns its markup, accessibility and enhancement lifecycle. Media/surface snippets retain the default Card and its measured elements.

## Layout and styling

Catalog S/M/L spans 2/2/4 columns; L spans 3 on the S grid. Only the media frame has a fixed ratio, selected with mediaAspect. The text area is added below it: two title lines for S/M, three for L, plus 12px padding on each side. S hides eyebrows. If any M/L item has an eyebrow, all cards reserve a separate label line, including blank items. Labels never consume title lines. S uses 12px titles, M 14px and L 18px. Titles clamp visually while their full text remains in the link's accessible name and title attribute.

All grid rows share the tallest required card height, including rows with short titles or missing labels. Editorial cards retain natural copy, independent title/action links and bottom-aligned footers/actions. Descriptions, children and footers are editorial-only. A complete card replacement must fill its slot and use the supplied layout context to retain alignment.

Use mediaFit="contain" for complete objects with an 8px media inset, or mediaFit="cover" for edge-to-edge cropped photos. Both use the same selected mediaAspect. ImageData.aspect/objectFit do not override this collection-level contract. Compare 3:2 and 1:1 in `/examples/cards/`.

Per-item size and the old auto-fit minimum widths were removed in 0.2. See [migration](Migrating-to-0.2).

## Accessibility and SSR

A catalog card with href is one native link. Do not put links/buttons into its media/surface snippets. Editorial cards use article markup, with separate title and action links. Heading levels inherit from the surrounding section. All content and links render on the server; attachment callbacks run after hydration.

Related: [Card and Image](Card-and-Image), [CarouselSection](CarouselSection), [Section and grids](Section-and-ContentGrid).
