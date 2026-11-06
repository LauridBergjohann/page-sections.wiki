# ContentPage and PageShell

ContentPage is the main content container. PageShell is an optional ancestor that shares a theme across the page and independent navigation.

```svelte
<script lang="ts">
  import { PageShell, ContentPage, Section, type ContentPageData } from '@page-sections/svelte';
  const page: ContentPageData = {
    title: 'Growing together', pageTitle: 'Growing together | Garden journal',
    eyebrow: 'Our journal', intro: 'Notes from a shared garden.',
    breadcrumbs: [{ label: 'Home', href: '/' }, { label: 'Journal' }]
  };
</script>
<PageShell mode="light" theme={{ accent: '#286449', radius: '12px' }}>
  <ContentPage {page} sectionNavigation="sidebar" navigationLabel="In this article">
    <Section section={{ id: 'spring', title: 'Spring', headline: 'Planting the first seeds' }}>
      <p>Choose a sunny patch and start small.</p>
    </Section>
    <Section section={{ id: 'summer', title: 'Summer', headline: 'Caring for new growth' }}>
      <p>Water regularly and share what you learn.</p>
    </Section>
  </ContentPage>
</PageShell>
```

## ContentPage props

| Prop | Type | Required / default |
| --- | --- | --- |
| `page` | `ContentPageData` | Required |
| `children` | `Snippet` | Optional; no content by default |
| `sectionNavigation` | `boolean` or `'horizontal'` or `'sidebar'` | `false`; true means horizontal |
| `navigationLabel` | `string` | Defaults through SectionNavigation to `On this page` |
| `theme` | `PageTheme` | Optional; CSS overrides scoped to the main element |
| `class` | `string` | Empty string |

ContentPageData fields:

| Field | Type | Meaning / default |
| --- | --- | --- |
| `title` | `string`, required | Visible h1 and fallback browser title |
| `pageTitle` | `string` | Browser title; defaults to title |
| `eyebrow` | `string` | Optional text above h1 |
| `intro` | `string` | Optional introduction below h1 |
| `breadcrumbs` | `Breadcrumb[]` | Rendered by the default title header |
| `hero` | `HeroSectionData` | Replaces the default header with a hero h1; a header snippet takes priority |
| `bodyLayout` | wide/narrow | wide; narrow caps all sections together at narrowMax |
| `bodySpacing` | SectionDefinition spacing | none; vertical space around the section body |

### Custom page headers and host metadata

ContentPage keeps its default title area unless `showHeader={false}` is set, page.hero is supplied, or a `header` snippet replaces it. The snippet receives `(page, titleId)`; assign `titleId` to its heading to label main. `showHeader={false}` also suppresses a supplied header snippet. Use `manageDocumentTitle={false}` when the host route manages its document title. Standard HTML attributes such as `id`, `lang`, `aria-label` and `aria-labelledby` are forwarded to main; styling remains controlled through `theme` and `class`.

```svelte
<script>
  import { ContentPage, HeroSection } from '@page-sections/svelte';
</script>
<svelte:head><title>Our garden | Journal</title></svelte:head>
<ContentPage page={{ title: 'Our garden' }} showHeader={false} manageDocumentTitle={false}
  id="content" lang="en" aria-labelledby="welcome-title">
  <HeroSection section={{ id: 'welcome', title: 'Our garden', headingLevel: 1 }} />
</ContentPage>
```

Hero headings use the ID `${section.id}-title`. Without a visible page header or explicit accessible label, ContentPage labels main with `page.title`. Provide exactly one page-level h1 in your own header or content. Section navigation remains available in all header modes.



## PageShell props

| Prop | Type | Required / default |
| --- | --- | --- |
| `children` | `Snippet` | Optional |
| `theme` | `PageTheme` | Optional; inherited CSS defaults |
| `mode` | `'light'` or `'dark'` | Unset; no system-mode detection or persistence |

An explicit mode also informs descendant Image components when choosing `srcDark`. Without an explicit mode, images can use the system dark preference; this does not automatically switch the shell's palette. A nested `mode="light"` does not reset inherited dark CSS values; see [Themes and Styling](Themes-and-Styling.md).

## Layout and accessibility

ContentPage caps content width and creates the grid container. A sidebar uses a 14rem column at viewport widths of 1200px or more; below that it sits above the sections. The standalone SectionNavigation sidebar variant remains a vertical list.

The page renders a labelled main landmark, h1 and document title. Section navigation is produced after children register during SSR, then positioned above/beside them with CSS. DOM reading and keyboard order still place it after the content. Supply any skip links before the page; there is no active-section observer or automatic focus management.

An internal SectionSurfaceGroup joins backgrounds. Registration is request-local. The content and links work without JavaScript when the host renders HTML on the server.

Related: [Section and ContentGrid](Section-and-ContentGrid.md), [Breadcrumbs and Section Navigation](Breadcrumbs-and-Section-Navigation.md), [Responsive Layout](Responsive-Layout-and-Breakpoints.md).
