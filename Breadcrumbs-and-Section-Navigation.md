# Breadcrumbs and Section Navigation

Breadcrumbs show a page's location in the site hierarchy. SectionNavigation links to anchors on one page. Neither component owns routing or watches scroll position.

```svelte
<script>
  import { Breadcrumbs, SectionNavigation, Section } from '@page-sections/svelte';
  import '@page-sections/svelte/styles.css';
</script>
<div class="ps-shell">
  <Breadcrumbs items={[{ label: 'Home', href: '/' }, { label: 'Guides', href: '/guides' }, { label: 'Planting' }]} />
  <SectionNavigation label="In this guide" items={[{ id: 'preparation', title: 'Preparation' }, { id: 'planting', title: 'Planting' }]} />
  <Section section={{ id: 'preparation', title: 'Preparation', headline: 'Prepare the soil' }}><p>Loosen the surface.</p></Section>
  <Section section={{ id: 'planting', title: 'Planting', headline: 'Sow the seeds' }}><p>Follow the packet instructions.</p></Section>
</div>
```

## Breadcrumbs

| Prop | Type | Default |
| --- | --- | --- |
| `items` | `Breadcrumb[]` | Required |
| `label` | `string` | Breadcrumb |

Breadcrumb has required `label: string` and optional `href: string`. Earlier items with href render links. The last item always renders text with aria-current=page, even if it has href. Earlier items without href are plain text. A labelled nav contains an ordered list; separators are CSS, and long paths wrap. An empty array still renders the nav/list; ContentPage avoids rendering Breadcrumbs for an empty array.

Set `page.breadcrumbs` on ContentPage for automatic rendering. ContentPage does not expose the Breadcrumbs label prop, so use a separately rendered Breadcrumbs component if a custom landmark label is needed.

## SectionNavigation

| Prop | Type | Default |
| --- | --- | --- |
| `items` | `SectionNavigationItem[]` | Required |
| `label` | `string` | On this page |
| `variant` | `'horizontal'` or `'sidebar'` | horizontal |

SectionNavigationItem is `{ id: string; title: string }`. Links use `#id`; provide IDs matching real sections. Horizontal lists wrap; sidebar lists stack vertically at all widths. An empty array renders nothing. It does not register sections, validate IDs, track an active section, add aria-current, or make itself sticky.

## Automatic section navigation

ContentPage's `sectionNavigation` prop builds items from descendant Section registrations. True means horizontal; `'sidebar'` adds a page-level 14rem sidebar at 1000px viewport width and above. Narrower pages place it above the content. Its `navigationLabel` sets the landmark label.

Registration happens during server rendering, before the navigation is evaluated. To accomplish this, the navigation follows sections in DOM order even when CSS positions it above them. Keyboard and assistive-technology order follows the DOM. The links are native and work without JavaScript; dynamic metadata and keyed reordering update after hydration. Supply skip links separately if needed.

Related: [ContentPage and PageShell](https://github.com/LauridBergjohann/page-sections/wiki/ContentPage-and-PageShell), [Navigation and Satellites](https://github.com/LauridBergjohann/page-sections/wiki/Navigation-and-Satellites), [Core API](https://github.com/LauridBergjohann/page-sections/wiki/Core-API).
