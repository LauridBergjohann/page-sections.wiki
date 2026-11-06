# Navigation and Satellites

Navigation arranges a central menu and optional left/right controls. These controls are called satellites: they might select a language, change a theme or contain an application-specific action. Navigation works without ContentPage, PageShell or a router.

```svelte
<script lang="ts">
  import { PageShell, Navigation, MainMenu, ButtonGroup } from '@page-sections/svelte';
  let mode = $state<'light' | 'dark'>('light');
</script>
<PageShell {mode}>
  <Navigation>
    {#snippet menu()}
      <MainMenu items={[
        { id: 'home', label: 'Home', href: '/', current: true },
        { id: 'guides', label: 'Guides', href: '/guides', children: [
          { id: 'seeds', label: 'Seeds', href: '/guides/seeds' }
        ] }
      ]} />
    {/snippet}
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
| `menu` | `Snippet` | Optional; central container still renders when omitted |
| `left` | `Snippet` | Optional; no left satellite when omitted |
| `right` | `Snippet` | Optional; no right satellite when omitted |
| `brand` | `Snippet` | Optional logo/header content |
| `settingsIcon` | `Snippet` | Optional decorative icon; defaults to a gear |
| `settingsLabel` | `string` | Settings; accessible disclosure label and panel heading |
| `label` | `string` | Main navigation |

Use named snippets; there is no ordinary children prop, sticky behavior, route hook or attribute forwarding. Below 1600px, the header has a 66px minimum height and its native Settings disclosure contains the left/right controls. It works without JavaScript; Escape and outside-click dismissal enhance it after hydration. At 1600px, the header has a 64px minimum height and 16px top inset, with satellites positioned 28px from the top and viewport edges. The central width is min(content maximum, viewport minus 272px), switching to min(content maximum, viewport) at 1809px. Satellite minimum dimensions are 80 by 40px; keep their contents compact.

Controls render in both the wide satellite containers and the compact disclosure; CSS exposes only the appropriate copy. Keep selection state in their parent, and avoid hard-coded DOM IDs inside repeated snippets (component-local `$props.id()` is suitable). Resizing to XL closes the disclosure. The host application owns closing it after client-side navigation. Brand content and menu links remain in the header at all widths; use responsive application styles for long labels. Colors, borders, radius and menu maximum width use shared CSS variables.

## MainMenu

The only prop is required `items: MenuItem[]`. An empty list produces an empty list element.

| MenuItem field | Type | Behavior |
| --- | --- | --- |
| `id` | `string`, required | Unique within its sibling list |
| `label` | `string`, required | Visible text |
| `href` | `string` | Native URL; passed through safeHref |
| `current` | `boolean` | When true, linked item has aria-current=page |
| `children` | `MenuItem[]` | A nonempty list creates details/summary with nested entries |

A group with both children and href shows its label as a summary and its destination link inside the disclosure. For a leaf, supply href to make it navigable. Groups open through native click, touch, Enter or Space. MainMenu uses document list semantics rather than application-menu keyboard conventions. It does not detect the route, close groups on navigation, implement Escape handling or position dropdown overlays; the application owns any specialized menu interaction.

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

Site navigation, [breadcrumbs and section navigation](https://github.com/LauridBergjohann/page-sections/wiki/Breadcrumbs-and-Section-Navigation) answer different questions: where can I go, where am I in the site, and what is on this page? Give each landmark a suitable label.
