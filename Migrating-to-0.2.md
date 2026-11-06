# Migrating to 0.2

Version 0.2 unifies the native layout with the canonical Spatial Elements geometry and adds content structures for ordinary websites.

## Required changes from 0.1.1

1. Choose cardVariant="editorial" for cards with descriptions, snippets, footers or separate actions. The default catalog variant uses a media frame plus independent title space; its safe href makes the entire card a link.
2. Remove CardItem.size. Set one cardSize on the collection. Catalog S/M/L spans 2/2/4 columns, except L spans 3 in the S grid. Use editorial itemSpan for responsive content columns.
3. Remove PageTheme.contentMax and old per-size grid, ps-card-min and ps-carousel-card-width overrides. The 1536px cap and grid geometry are shared contracts. Use narrowMax and page.bodyLayout='narrow' for reading widths.
4. Review inherited heading levels. Sections/cards/panels now follow their nesting context (up to h6). Explicit headingLevel remains available. Authored Markdown headings are unchanged.
5. Review spacing: named spacing is a multiple of the active grid gap; nested text/panels omit redundant gutters. Nested grids establish their own container and one gutter pair.
6. Surface rounding starts at viewport XL; detail groups force standard backgrounds and lose rounding at 3XL. Breadcrumb sizes now follow viewport tokens.

## Card media and text

Set mediaAspect="3/2", "4/3" or "1/1" on a collection; the default is 3/2. Use mediaFit="contain" (catalog default, inset 8px) for complete objects, or "cover" (editorial default) for cropped photos. These props override per-image aspect/fit within cards. S now spans two columns with a 12px title; M uses 14px. S/M titles reserve two lines and L three. M/L eyebrows add a separate line consistently across the collection. Grid rows share a height.

When adopting this release in Spatial Elements, start with mediaAspect="1/1" and mediaFit="contain". Remove the old square-card and 75/25 split assumptions, and update virtual row heights, camera fitting, transition rectangles and appearance tests to the new measurements. Keep the title budget independent of labels, and use the actual inner media element for poster/geometry parity. This is a deliberate revision of the Beta.8 card specification.

## Replacing website-specific sections

| Website content | Public model/component |
| --- | --- |
| Home introduction with artwork | ContentPageData.hero, composition=artwork |
| Project/feature cards with copy and links | cardGrid with cardVariant=editorial, itemSpan, footer and actions |
| About/biography and fact columns | grid with nested richText and panel sections |
| Legal paragraphs and addresses | bodyLayout=narrow, richText blocks: paragraph/address/list |
| Inline email/contact links | InlineText link runs |
| Notes and calls to action | panel section or nested panel block |
| Catalog list and native carousel | cardGrid/carousel with catalog S/M/L |
| Responsive main menu and settings | Navigation items, brand, left/right, closeKey |

See the demo routes `/examples/`, `/examples/legal/` and `/examples/cards/`. These use only ContentPage, Sections and serializable data. `/examples/integration/` exercises element attachment and selection lifecycles.

## Release and adoption sequence

Both packages advance together to 0.2.0 through the fixed Changesets group. The feature branch contains a minor changeset; the existing release workflow creates the version PR. Review/merge that PR and verify the published artifacts before upgrading a consuming site.

After publication, migrate bergjohann-com's remaining adapters to these public models and remove redundant geometry overrides. Spatial Elements follows afterward: its stage, virtual scroll, GPU surfaces and camera interactions remain host-owned. CardElements/oncardready and media/surface snippets provide attachment boundaries; the native carousel is not a replacement for the spatial selection engine.

Related: [CardGridSection](CardGridSection), [RichTextSection](RichTextSection), [Navigation](Navigation-and-Satellites).
