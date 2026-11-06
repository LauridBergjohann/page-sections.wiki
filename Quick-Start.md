# Quick Start

After [installation](Installation.md), add a page with a text introduction and a collection of links:

```svelte
<script lang="ts">
  import { ContentPage, RichTextSection, CardGridSection, type ContentPageData } from '@page-sections/svelte';
  const page: ContentPageData = {
    title: 'The reading room', intro: 'Guides for curious people.',
    breadcrumbs: [{ label: 'Home', href: '/' }, { label: 'Reading room' }]
  };
</script>
<ContentPage {page} sectionNavigation>
  <RichTextSection section={{ id: 'start', title: 'Start here', headline: 'Make yourself at home',
    body: 'Choose a guide, or explore the **whole collection**.' }} />
  <CardGridSection section={{ id: 'guides', title: 'Guides', headline: 'Your next read', background: { color: 'muted' } }}
    list={[
      { id: 'design', title: 'Designing a small garden', href: '/guides/design' },
      { id: 'seasons', title: 'Understanding the seasons', href: '/guides/seasons' }
    ]} />
</ContentPage>
```

ContentPage creates the document title, an `h1`, breadcrumbs and a page-local section registry. Each Section contributes its `id` and `title` to the optional index. `headline` controls the visible section heading, so navigation labels can remain short.

Inspect the result with JavaScript disabled **after enabling SSR/prerendering in your application**. Text and links should already be in the HTML response.

Next, [arrange content in columns](Section-and-ContentGrid.md), [add standalone navigation](Navigation-and-Satellites.md), or [describe the page as data](Data-Models-and-Custom-Sections.md).
