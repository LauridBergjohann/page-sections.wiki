# HeroSection

Use HeroSection for a prominent introduction or call to action. It combines an optional image with a readable copy area; omit the image for a text-led hero.

```svelte
<script>
  import { ContentPage, HeroSection } from '@page-sections/svelte';
</script>
<ContentPage page={{ title: 'The garden project' }}>
  <HeroSection section={{ id: 'welcome', title: 'Welcome', eyebrow: 'Open to everyone',
    headline: 'Grow something together', introduction: 'A shared space for small beginnings.',
    size: 'm', textBackground: true,
    image: { src: '/images/garden.jpg', alt: 'Neighbours working in a garden', width: 1200, height: 800 },
    actions: [{ label: 'Plan your visit', href: '/visit' }] }}>
    <p>No experience needed.</p>
  </HeroSection>
</ContentPage>
```

## Props and configuration

| Prop | Type | Default |
| --- | --- | --- |
| `section` | `Omit<HeroSectionData, 'type'>` | Required |
| `children` | `Snippet` | Optional extra content below actions |

Section accepts all [SectionDefinition fields](https://github.com/LauridBergjohann/page-sections/wiki/Section-and-ContentGrid), with these additions and specific behaviors:

| Field | Type | Default / behavior |
| --- | --- | --- |
| `image` | `ImageData` | Optional; loaded eagerly |
| `size` | `'s'`, `'m'`, `'l'` | m; minimum height 18rem, 28rem, 36rem respectively |
| `textBackground` | `boolean` | true unless explicitly false |
| `actions` | `{ label: string; href: string }[]` | Optional native links |
| `headline` | `string` | Falls back to title |
| `eyebrow`, `introduction` | `string` | Rendered in the hero copy |
| `headingLevel` | `1`, `2` or `3` | Defaults to h2; use h1 when the hero owns the page heading |

The outer Section receives headline/eyebrow/introduction cleared to avoid rendering them twice. It retains the section title as its accessible label. The data-driven discriminator is `type: 'hero'`.

## Styling, responsive behavior and accessibility

Copy uses responsive padding/margins and a maximum width of 44rem. The heading scales from 2rem to 4.5rem. The optional panel mixes `--ps-section-standard` with transparency; corners use `--ps-radius`. The image fills the hero's background area, respecting ImageData's fit choice. Content can grow beyond the minimum height.

Provide appropriate image alt text, or `alt: ''` for decorative imagery. Actions remain native links in SSR HTML. The heading ID is `${section.id}-title`. There is no slideshow, autoplay or special client initialization.

Related: [Card and Image](https://github.com/LauridBergjohann/page-sections/wiki/Card-and-Image), [ContentPage and PageShell](https://github.com/LauridBergjohann/page-sections/wiki/ContentPage-and-PageShell).
