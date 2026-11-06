# Pages and Sections

Use a small set of composable containers rather than a separate page format for every layout.

| Building block | Responsibility |
| --- | --- |
| PageShell | Optional shared theme and explicit color mode. Renders a div, not a page landmark. |
| Navigation | Site-level menu and optional satellites, independently of the page. |
| ContentPage | Main landmark, title, introduction, breadcrumbs and section registry. |
| Section | A meaningful content region with an anchor, navigation label and optional visible heading. |
| ContentGrid | Column layout for explicit ContentBlocks. |
| ContentBlock | Responsive column span; no automatic heading or registration. |
| Sections | Render an array of serializable section models. |

```svelte
<script>
  import { PageShell, Navigation, MainMenu, ContentPage, Section } from '@page-sections/svelte';
</script>
<PageShell>
  <Navigation>
    {#snippet menu()}<MainMenu items={[{ id: 'home', label: 'Home', href: '/' }]} />{/snippet}
  </Navigation>
  <ContentPage page={{ title: 'A simple page' }}>
    <Section section={{ id: 'intro', title: 'Introduction', headline: 'Welcome' }}>
      <p>Your content stays normal Svelte markup.</p>
    </Section>
  </ContentPage>
</PageShell>
```

ContentPage does not own the main menu or interpret a `page.sections` array. Put Navigation alongside it and render children or a Sections component explicitly. Avoid nesting ContentPages: each renders a main landmark and page heading.

Sections can be standalone. Within a ContentPage their anchors must be unique and match `^[a-z][a-z0-9-]*$`; registration rejects blank labels and duplicates. Prefer these conventions outside a page as well.

Use declarative markup when content is authored in Svelte. Use data-driven Sections for CMS content, and provide custom renderers for domain-specific structures. Both paths use the same components and models.

Continue with [ContentPage and PageShell](https://github.com/LauridBergjohann/page-sections/wiki/ContentPage-and-PageShell), [Section and ContentGrid](https://github.com/LauridBergjohann/page-sections/wiki/Section-and-ContentGrid), and [Data Models and Custom Sections](https://github.com/LauridBergjohann/page-sections/wiki/Data-Models-and-Custom-Sections).
