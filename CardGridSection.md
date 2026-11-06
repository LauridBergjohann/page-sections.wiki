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
| `itemSpan` | `ContentSpan` | xs=4, s=3, m=4, l=4; editorial only |
| `textAlign` | start/center | start |
| `media`, `surface` | `Snippet<[T]>` | Optional replacements for card parts |
| `itemContent` | `Snippet<[T]>` | Extra editorial copy |
| `card` | `Snippet<[T, { cardSize: CardSize; variant: CardVariant; textAlign: 'start' \| 'center' }]>` | Optional complete card replacement |
| `oncardready` | `(parts: CardElements<T>) => void \| (() => void)` | Attachment/cleanup hook for default Card |

A complete card replacement owns its markup, accessibility and enhancement lifecycle. Media/surface snippets retain the default Card and its measured elements.

## Layout and styling

Catalog S/M/L spans 1/2/4 columns; L spans 3 on the S grid. All cards are square. Title/eyebrow typography, text rows, 4px/2px text insets and the centered 4:3 media fit follow layoutTokens.cards and resolveCardLayout. S hides eyebrows; M has two total text rows, L three. Titles are clamped visually while their full text remains in the link's accessible name and title attribute.

Editorial cards have natural content height, aligned row heights and independent title/action links. Descriptions, children and footers are visible only in editorial mode. Choose image aspect ratios explicitly for consistent image heights.

Per-item size and the old auto-fit minimum widths were removed in 0.2. See [migration](Migrating-to-0.2.md).

## Accessibility and SSR

A catalog card with href is one native link. Do not put links/buttons into its media/surface snippets. Editorial cards use article markup, with separate title and action links. Heading levels inherit from the surrounding section. All content and links render on the server; attachment callbacks run after hydration.

Related: [Card and Image](Card-and-Image.md), [CarouselSection](CarouselSection.md), [Section and grids](Section-and-ContentGrid.md).
