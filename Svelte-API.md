# Svelte API

Import components from `@page-sections/svelte`. All 20 public components are listed below. Component props are documented on the linked pages; this index shows where to start, without duplicating the full reference.

| Export | Purpose / required props | Reference |
| --- | --- | --- |
| `ContentPage` | Main content; page | [Pages](https://github.com/LauridBergjohann/page-sections/wiki/ContentPage-and-PageShell) |
| `PageShell` | Shared theme/mode; none | [Pages](https://github.com/LauridBergjohann/page-sections/wiki/ContentPage-and-PageShell) |
| `Section` | General content region; section | [Section and grids](https://github.com/LauridBergjohann/page-sections/wiki/Section-and-ContentGrid) |
| `ContentGrid` | Responsive block grid; none | [Section and grids](https://github.com/LauridBergjohann/page-sections/wiki/Section-and-ContentGrid) |
| `ContentBlock` | Explicit grid span; none | [Section and grids](https://github.com/LauridBergjohann/page-sections/wiki/Section-and-ContentGrid) |
| `SectionSurfaceGroup` | Adjacent background corners; none | [Surface groups](https://github.com/LauridBergjohann/page-sections/wiki/Section-Backgrounds-and-Surface-Groups) |
| `HeroSection` | Prominent copy/image/actions; section | [HeroSection](https://github.com/LauridBergjohann/page-sections/wiki/HeroSection) |
| `RichTextSection` | Markdown/plain text; section | [RichTextSection](https://github.com/LauridBergjohann/page-sections/wiki/RichTextSection) |
| `ImageSection` | Image with optional text; section | [ImageSection](https://github.com/LauridBergjohann/page-sections/wiki/ImageSection) |
| `VideoSection` | HTML5/YouTube with optional text; section | [VideoSection](https://github.com/LauridBergjohann/page-sections/wiki/VideoSection) |
| `CardGridSection` | Responsive card collection; section, list | [CardGridSection](https://github.com/LauridBergjohann/page-sections/wiki/CardGridSection) |
| `CarouselSection` | Horizontal card collection; section, list | [CarouselSection](https://github.com/LauridBergjohann/page-sections/wiki/CarouselSection) |
| `Card` | Standalone article; item | [Card and Image](https://github.com/LauridBergjohann/page-sections/wiki/Card-and-Image) |
| `Image` | Shared picture/img renderer; image | [Card and Image](https://github.com/LauridBergjohann/page-sections/wiki/Card-and-Image) |
| `Navigation` | Independent menu and satellites; none | [Navigation](https://github.com/LauridBergjohann/page-sections/wiki/Navigation-and-Satellites) |
| `MainMenu` | Recursive native menu; items | [Navigation](https://github.com/LauridBergjohann/page-sections/wiki/Navigation-and-Satellites) |
| `ButtonGroup` | Labelled controls/links; items, label | [Navigation](https://github.com/LauridBergjohann/page-sections/wiki/Navigation-and-Satellites) |
| `Breadcrumbs` | Site ancestry; items | [Breadcrumbs and index](https://github.com/LauridBergjohann/page-sections/wiki/Breadcrumbs-and-Section-Navigation) |
| `SectionNavigation` | Explicit anchor list; items | [Breadcrumbs and index](https://github.com/LauridBergjohann/page-sections/wiki/Breadcrumbs-and-Section-Navigation) |
| `Sections` | Data-driven dispatcher; sections | [Data models](https://github.com/LauridBergjohann/page-sections/wiki/Data-Models-and-Custom-Sections) |

## Props and snippets

Svelte 5 snippets are used instead of named legacy slots. Navigation has menu/brand/left/right/settingsIcon snippets. Card has media(item)/children(item); the two collection sections have media(item)/itemContent(item), preserving a generic item subtype. Section, ContentPage, PageShell, ContentGrid, ContentBlock, SectionSurfaceGroup, HeroSection, ImageSection and VideoSection accept ordinary children snippets.

RichTextSection and Sections have no children prop. Section forwards ordinary HTMLElement attributes except id/children; ContentGrid and ContentBlock forward div attributes. ContentPage forwards main attributes (including id, lang and ARIA attributes), except style; use theme and class for styling. Other components do not accept general class/style or arbitrary HTML attributes. Configure them through documented props, section metadata and CSS variables.

Most predefined components accept `section: Omit<TheirSectionData, 'type'>`. CardGridSection and CarouselSection instead take shared SectionDefinition plus separate list/configuration props. `type` belongs to serialized sections rendered by Sections, not to a required declarative prop.

## Types and styles

The root export includes `export type * from '@page-sections/core'`. It does not re-export core runtime classes/functions/constants. Component prop interfaces are not separately named exports; use Svelte's ComponentProps where applicable or the shared data interfaces.

The only additional package entry point is `@page-sections/svelte/styles.css`. No internal component file, context symbol or generated CSS path is a supported deep import. See [Installation](https://github.com/LauridBergjohann/page-sections/wiki/Installation) for which components load shared CSS themselves.

## Rendering contract

These are Svelte source components compiled by the consuming toolchain. SSR requires host support. Text, native links and responsive layouts do not require hydration; button callbacks and reactive updates do. There are no routing, fetching, CMS, image-processing or automatic SSR configuration APIs.

Related: [Core API](https://github.com/LauridBergjohann/page-sections/wiki/Core-API), [SSR and Progressive Enhancement](https://github.com/LauridBergjohann/page-sections/wiki/SSR-and-Progressive-Enhancement).
