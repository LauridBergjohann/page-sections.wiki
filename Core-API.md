# Core API

All runtime functions, constants, classes and types below are exported from `@page-sections/core`. The package has no runtime dependencies, DOM requirement or rendering implementation. Svelte re-exports its types only.

## Layout constants and types

| Export | Value / shape |
| --- | --- |
| `layoutTokens` | Canonical JSON object; see complete token reference |
| `contentGridSizes` | Readonly tuple: xs, s, m, l |
| `viewportLayoutSizes` | Readonly tuple: xs, s, m, l, xl, 2xl, 3xl |
| `ContentGridSize` | Union of contentGridSizes values |
| `ViewportLayoutSize` | Union of viewportLayoutSizes values |
| `ContentSpan` | number or Partial<Record<ContentGridSize, number>> |
| `LayoutCardSize` | keyof layoutTokens.cards: s, m, l |
| `LayoutRect` | x, y, width, height: number |
| `LayoutInsets` | top, right, bottom, left: number |
| `ResponsiveLayoutInput` | Required width/height: number; optional scrollbarWidth: number, safeArea: Partial<LayoutInsets> |

ResponsiveLayoutInput is exported for integrations, but there is no public `resolveResponsiveLayout` function. Current resolver functions accept widths directly.

## Layout functions

| Function | Result and behavior |
| --- | --- |
| `resolveViewportLayout(width: number): ViewportLayoutSize` | Greatest matching viewport threshold; negative/nonfinite input becomes zero |
| `resolveContentGrid(width: number)` | size, width, minWidth, columns, gap, headlineSize, headlineLineHeight, bodySize, bodyLineHeight, headlineGap, columnWidth; width clamps to 0–1536 |
| `resolveContentSpan(span: ContentSpan \| undefined, grid: ContentGridSize): number` | Mobile-first inheritance, full-row default, integer validation and column-count clamp |
| `contentSpanWidth(width: number, span: number): number` | Pixel width for a numeric span including internal gaps, excluding outer gutters |
| `resolveCardLayout(containerWidth: number, cardSize: LayoutCardSize = 'm')` | Card token fields plus span, width, height, textHeight, media: LayoutRect |

For resolveCardLayout, s/m/l request 1/2/4 columns, except l uses 3 on the s grid. Width comes from contentSpanWidth; height equals width. Text height is `min(width, max(width / 4, rows * lineHeight + 2 * cardTextInset.block))`. The remaining area fits a centered 4:3 media rectangle. This utility does not control the Svelte collection components, whose cards grow with text.

```ts
import { resolveContentGrid, contentSpanWidth, resolveCardLayout } from '@page-sections/core';
const grid = resolveContentGrid(840);
console.log(grid.size, grid.columns, contentSpanWidth(840, 3)); // m, 8, 293
const card = resolveCardLayout(840, 'm');
console.log(card.width, card.height, card.media);
```

## SectionRegistry and SECTION_REGISTRY

`new SectionRegistry(changed?: () => void)` creates a navigation registry. `SECTION_REGISTRY` is its exported context-key symbol, not a singleton registry.

| Member | Behavior |
| --- | --- |
| `sections` getter | Fresh SectionNavigationItem[] with detached item copies, in registry order |
| `register(section: SectionDefinition)` | Returns update(next: SectionDefinition) and unregister() lifecycle methods |
| `order(ids: readonly string[])` | Sorts by supplied IDs; unspecified registrations follow in their existing order |

Registration checks nonblank titles, IDs matching `^[a-z][a-z0-9-]*$`, and page-local uniqueness. Changes call the callback. Updating unchanged metadata emits nothing. Unregister is idempotent, and subsequent updates on that handle do nothing. The registry stores id/title only, not content. Create one per page/request; Svelte ContentPage handles this automatically.

```ts
import { SectionRegistry } from '@page-sections/core';
const registry = new SectionRegistry();
const handle = registry.register({ id: 'intro', title: 'Introduction' });
handle.update({ id: 'intro', title: 'Start here' });
console.log(registry.sections);
handle.unregister();
```

## Background normalization

`normalizeSectionBackground(background: SectionBackground | undefined, context: SectionBackgroundContext = {}): ResolvedSectionBackground` returns effective background values. `context.pageKind?: 'content' | 'detail'`; detail forces standard size. Ordinary Svelte Section calls the normalizer without a pageKind.

`ResolvedSectionBackground` has color: SectionBackgroundColor, size: standard/full, gradient: boolean, cssBackground: string and optional diagnostic: SectionBackgroundDiagnostic.

SectionBackgroundDiagnostic fields: code (`gradient-requires-full-background`), message: string, requestedColor: SectionBackgroundColor, requestedSize: standard/full, pageKind: content/detail/undefined, effectiveColor: transparent/standard/muted. Gradients with an effective standard size resolve to their end color.

`createSectionBackgroundNormalizer(report?: (diagnostic: SectionBackgroundDiagnostic) => void)` returns `(background, context) => ResolvedSectionBackground`. Unlike the direct function, the returned function's context argument is required (pass `{}`). It reports each requested-color/size/pageKind combination once per normalizer instance. No global state or automatic console logger is used.

```ts
import { createSectionBackgroundNormalizer } from '@page-sections/core';
const normalize = createSectionBackgroundNormalizer(diagnostic => console.warn(diagnostic.message));
const background = normalize({ color: 'standardToMuted', size: 'full' }, { pageKind: 'content' });
console.log(background.cssBackground);
```

## SectionSurfaceRegistry and SECTION_SURFACES

`new SectionSurfaceRegistry(changed?: () => void)` tracks presentation order. `SECTION_SURFACES` is the exported context-key symbol.

- `register(surface: Pick<ResolvedSectionBackground, 'color' | 'size'>)` returns a numeric id, update(next) and unregister(). IDs increase within that instance.
- `order(ids: readonly number[])` deduplicates known IDs and appends unspecified registrations.
- `corners` returns `{ id: number; top: boolean; bottom: boolean }[]`. Standard nontransparent neighbors join regardless of color; transparent/full surfaces break the group.
- Updates after unregister do nothing. A changed callback runs when registration, surface values or order change.

The input alias Surface is internal and is not a named package export. Use the structural Pick type above. See [Section Backgrounds and Surface Groups](https://github.com/LauridBergjohann/page-sections/wiki/Section-Backgrounds-and-Surface-Groups).

## Theme and URL helpers

`themeStyle(theme: PageTheme = {}): string` maps recognized fields to semicolon-separated `--ps-*` declarations. Unknown keys or values containing `;`, `{`, `}`, `<` or `>` throw. This prevents additional declaration injection but does not validate arbitrary CSS grammar. Defaults to an empty string; palette defaults live in CSS.

`safeHref(href: string | undefined): string | undefined` returns undefined for unsupported URI schemes; permits http, https, mailto, tel and strings without a scheme. It strips control/space characters for the scheme check but returns the original accepted string. It is not URL normalization, domain allowlisting or comprehensive untrusted-content validation.

## Content type index

Every public content type is covered here or on its linked component page:

| Types | Reference |
| --- | --- |
| `SectionDefinition`, `SectionNavigationItem` | [Section fields](https://github.com/LauridBergjohann/page-sections/wiki/Section-and-ContentGrid); navigation item is Pick<SectionDefinition, id/title> |
| `SectionBackground`, `SectionBackgroundColor` | [Backgrounds](https://github.com/LauridBergjohann/page-sections/wiki/Section-Backgrounds-and-Surface-Groups) |
| `SectionBackgroundContext`, `SectionBackgroundDiagnostic`, `ResolvedSectionBackground` | Background normalization above |
| `ContentPageData`, `PageData` | [Page props](https://github.com/LauridBergjohann/page-sections/wiki/ContentPage-and-PageShell) and [data models](https://github.com/LauridBergjohann/page-sections/wiki/Data-Models-and-Custom-Sections) |
| `SectionTypeMap`, `SectionData`, `GridSectionData` | [Data models and extension](https://github.com/LauridBergjohann/page-sections/wiki/Data-Models-and-Custom-Sections) |
| `HeroSectionData`, `RichTextSectionData`, `ImageSectionData`, `VideoSectionData`, `CardGridSectionData`, `CarouselSectionData` | [Built-in model table](https://github.com/LauridBergjohann/page-sections/wiki/Data-Models-and-Custom-Sections) |
| `CardItem`, `CardSize`, `ImageData`, `ImageAspect` | [Card and Image](https://github.com/LauridBergjohann/page-sections/wiki/Card-and-Image) |
| `VideoData` | [VideoSection](https://github.com/LauridBergjohann/page-sections/wiki/VideoSection) |
| `MenuItem`, `ButtonGroupItem` | [Navigation and Satellites](https://github.com/LauridBergjohann/page-sections/wiki/Navigation-and-Satellites) |
| `Breadcrumb` | [Breadcrumbs](https://github.com/LauridBergjohann/page-sections/wiki/Breadcrumbs-and-Section-Navigation) |
| `PageTheme` | [Themes and Styling](https://github.com/LauridBergjohann/page-sections/wiki/Themes-and-Styling) |

There is no runtime JSON schema/validator export. Applications validate externally supplied content. See [CSS Variables and Layout Tokens](https://github.com/LauridBergjohann/page-sections/wiki/CSS-Variables-and-Layout-Tokens) for all token values.
