# Svelte API

Import components from `@page-sections/svelte`. The public components are listed below. Component props are documented on the linked pages; this index shows where to start, without duplicating the full reference.

| Export | Purpose / required props | Reference |
| --- | --- | --- |
| `ContentPage` | Main content; page | [Pages](ContentPage-and-PageShell.md) |
| `PageShell` | Shared theme/mode; none | [Pages](ContentPage-and-PageShell.md) |
| `Section` | General content region; section | [Section and grids](Section-and-ContentGrid.md) |
| `ContentGrid` | Responsive block grid; none | [Section and grids](Section-and-ContentGrid.md) |
| `ContentBlock` | Explicit grid span; none | [Section and grids](Section-and-ContentGrid.md) |
| `SectionSurfaceGroup` | Adjacent background corners; none | [Surface groups](Section-Backgrounds-and-Surface-Groups.md) |
| `HeroSection` | Prominent copy/image/actions; section | [HeroSection](HeroSection.md) |
| `RichTextSection` | Markdown, plain text or blocks; section | [RichTextSection](RichTextSection.md) |
| `RichTextContent` | Text without a section wrapper; content | [RichTextSection](RichTextSection.md) |
| `InlineTextContent` | Escaped inline runs; text | [RichTextSection](RichTextSection.md) |
| `Actions` | Native action links; optional actions | [Panels](PanelSection.md) |
| `ContentPanel` | Reusable inset panel; no required props | [Panels](PanelSection.md) |
| `PanelSection` | Panel with section metadata; section | [Panels](PanelSection.md) |
| `ImageSection` | Image with optional text; section | [ImageSection](ImageSection.md) |
| `VideoSection` | HTML5/YouTube with optional text; section | [VideoSection](VideoSection.md) |
| `CardGridSection` | Responsive card collection; section, list | [CardGridSection](CardGridSection.md) |
| `CarouselSection` | Horizontal card collection; section, list | [CarouselSection](CarouselSection.md) |
| `Card` | Standalone article; item | [Card and Image](Card-and-Image.md) |
| `Image` | Shared picture/img renderer; image | [Card and Image](Card-and-Image.md) |
| `Navigation` | Independent menu and satellites; none | [Navigation](Navigation-and-Satellites.md) |
| `MainMenu` | Recursive native menu; items | [Navigation](Navigation-and-Satellites.md) |
| `ButtonGroup` | Labelled controls/links; items, label | [Navigation](Navigation-and-Satellites.md) |
| `Breadcrumbs` | Site ancestry; items | [Breadcrumbs and index](Breadcrumbs-and-Section-Navigation.md) |
| `SectionNavigation` | Explicit anchor list; items | [Breadcrumbs and index](Breadcrumbs-and-Section-Navigation.md) |
| `Sections` | Data-driven dispatcher; sections | [Data models](Data-Models-and-Custom-Sections.md) |

## Props and snippets

Svelte 5 snippets are used instead of named legacy slots. Navigation has menu/brand/left/right/tools/settingsIcon/menuIcon snippets. Card has media(item)/surface(item)/children(item); the collections have media(item)/itemContent(item). CardGridSection also has surface(item) and a complete card(item, configuration) replacement. Generic item subtypes are preserved. Section, ContentPage, PageShell, ContentGrid, ContentBlock, SectionSurfaceGroup, HeroSection, ImageSection and VideoSection accept ordinary children snippets.

RichTextSection and Sections have no children prop. Section forwards ordinary HTMLElement attributes except id/children; ContentGrid and ContentBlock forward div attributes. ContentPage forwards main attributes (including id, lang and ARIA attributes), except style; use theme and class for styling. Card also forwards HTMLElement attributes, including class and event callbacks. Other components do not accept general class/style or arbitrary HTML attributes. Configure them through documented props, section metadata and CSS variables.

Most predefined components accept `section: Omit<TheirSectionData, 'type'>`. CardGridSection and CarouselSection instead take shared SectionDefinition plus separate list/configuration props. `type` belongs to serialized sections rendered by Sections, not to a required declarative prop.

## Types and styles

The root export includes `export type * from '@page-sections/core'` and the Svelte-specific `CardElements<T>` type (item, root, surface, media, copy, title). It does not re-export core runtime classes/functions/constants. Component prop interfaces are not separately named exports; use Svelte's ComponentProps where applicable or the shared data interfaces.

The only additional package entry point is `@page-sections/svelte/styles.css`. No internal component file, context symbol or generated CSS path is a supported deep import. See [Installation](Installation.md) for which components load shared CSS themselves.

## Rendering contract

These are Svelte source components compiled by the consuming toolchain. SSR requires host support. Text, native links and responsive layouts do not require hydration; button callbacks and reactive updates do. There are no routing, fetching, CMS, image-processing or automatic SSR configuration APIs.

Related: [Core API](Core-API.md), [SSR and Progressive Enhancement](SSR-and-Progressive-Enhancement.md).
