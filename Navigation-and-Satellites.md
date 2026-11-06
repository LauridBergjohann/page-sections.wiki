# Navigation and Satellites

Navigation arranges a central menu and optional left/right controls. These controls are called satellites: they might select a language, change a theme or contain an application-specific action. Navigation works without ContentPage, PageShell or a router.

```svelte
<script lang="ts">
  import { PageShell, Navigation, ButtonGroup } from '@page-sections/svelte';
  let mode = $state<'light' | 'dark'>('light');
</script>
<PageShell {mode}>
  <Navigation items={[
    { id: 'home', label: 'Home', href: '/', current: true },
    { id: 'guides', label: 'Guides', href: '/guides', children: [
      { id: 'seeds', label: 'Seeds', href: '/guides/seeds' }
    ] }
  ]} scrollBehavior="delayed">
    {#snippet brand()}<a href="/">Garden journal</a>{/snippet}
    {#snippet left()}
      <ButtonGroup label="Language" items={[
        { id: 'en', label: 'EN', href: '/en', selected: true },
        { id: 'de', label: 'DE', href: '/de' }
      ]} />
    {/snippet}
    {#snippet right()}
      <ButtonGroup label="Theme" items={[
        { id: 'light', label: 'Light', selected: mode === 'light' },
        { id: 'dark', label: 'Dark', selected: mode === 'dark' }
      ]} onselect={item => { mode = item.id === 'dark' ? 'dark' : 'light'; }} />
    {/snippet}
  </Navigation>
</PageShell>
```

## Navigation props

| Prop | Type | Default |
| --- | --- | --- |
| `items` | `MenuItem[]` | Optional native responsive menu |
| `menu` | `Snippet` | Optional custom central content; takes precedence over desktop items |
| `tools` | `Snippet` | Optional header controls |
| `menuIcon` | `Snippet` | Decorative compact-menu icon |
| `menuLabel` | `string` | Open navigation |
| `closeKey` | `unknown` | A changed value closes all disclosures; bind the route path |
| `scrollBehavior` | static/delayed/fixed | static |
| `left` | `Snippet` | Optional; no left satellite when omitted |
| `right` | `Snippet` | Optional; no right satellite when omitted |
| `brand` | `Snippet` | Optional logo/header content |
| `settingsIcon` | `Snippet` | Optional decorative icon; defaults to a gear |
| `settingsLabel` | `string` | Settings; accessible disclosure label and panel heading |
| `label` | `string` | Main navigation |

Use named snippets for branded content and controls. With items, navigation is a native details disclosure below 1200px and a desktop menu above it. Put the logo and skip link inside brand. Custom menu snippets own their responsive behavior; omit items when supplying a complete custom menu. Header tools remain visible at every size.

Below XL (1600px), the header spans available width and has a 66px minimum height. Its Settings disclosure contains the left/right controls. At XL, the header has a 64px minimum height and 16px top inset; its width is min(1536px, available width minus 272px). At 2XL (1809px) it is exactly 1536px when space permits, including border and padding. Satellites are 80 by 40px at 28px from the top and viewport edges. Keep brand, controls and desktop item labels compact enough to fit; arbitrary oversized custom content can grow the header.

Static navigation scrolls with the document. Delayed navigation stays still for the first 112px, then moves with the document; fixed reserves its normal height and stays at the top. Mount Navigation at the viewport level and avoid a scrolling/clipping ancestor when using delayed/fixed. There is no window-scroll listener or application router dependency.

Links, item disclosures and Settings work without JavaScript. After hydration, Escape returns focus to the active disclosure summary, clicks outside navigation close its disclosures, and link activation closes them too. Bind closeKey to the host route for programmatic navigation. Resizing closes compact menus/settings when their desktop equivalents appear. Desktop nested item disclosures use overlays so they do not enlarge the header.

Satellite controls render in both wide and compact containers; CSS exposes the appropriate copy. Keep state in their parent and avoid hard-coded IDs in repeated snippets. Geometry follows generated canonical tokens; colors, font and radius remain themeable.

## MainMenu

The only prop is required `items: MenuItem[]`. An empty list produces an empty list element.

| MenuItem field | Type | Behavior |
| --- | --- | --- |
| `id` | `string`, required | Unique within its sibling list |
| `label` | `string`, required | Visible text |
| `href` | `string` | Native URL; passed through safeHref |
| `current` | `boolean` | When true, linked item has aria-current=page |
| `children` | `MenuItem[]` | A nonempty list creates details/summary with nested entries |

A group with both children and href shows its label as a summary and its destination link inside the disclosure. For a leaf, supply href to make it navigable. Groups open through native click, touch, Enter or Space. MainMenu uses document list semantics rather than application-menu keyboard conventions. On its own it does not detect routes or add dismissal/overlay behavior. Navigation supplies those behaviors when given items.

## ButtonGroup

| Prop | Type | Default |
| --- | --- | --- |
| `items` | `ButtonGroupItem[]` | Required |
| `label` | `string` | Required accessible group label |
| `onselect` | `(item: ButtonGroupItem) => void` | Optional callback for button activation |

| ButtonGroupItem field | Type | Behavior |
| --- | --- | --- |
| `id` | `string`, required | Unique group key |
| `label` | `string`, required | Visible text |
| `href` | `string` | A non-disabled item with href becomes a native link |
| `selected` | `boolean` | Button aria-pressed or link aria-current=true; not updated internally |
| `disabled` | `boolean` | Renders a disabled button, even if href exists |

Button activation calls onselect; links navigate normally and do not call it. There is no radio-group selection algorithm or automatic state mutation. Buttons use type=button and normal keyboard focus; the wrapper has role=group and its label. Rendered buttons require JavaScript for their callbacks; links remain functional in SSR HTML.

MainMenu and ButtonGroup do not import full shared theme styles on their own. Navigation does, or import the stylesheet explicitly when using them elsewhere.

Site navigation, [breadcrumbs and section navigation](Breadcrumbs-and-Section-Navigation.md) answer different questions: where can I go, where am I in the site, and what is on this page? Give each landmark a suitable label.
