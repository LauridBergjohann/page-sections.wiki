# RichTextSection

Use RichTextSection for paragraphs, lists and other authored text. Choose Markdown for structured content or plain text when formatting should remain literal.

```svelte
<script>
  import { RichTextSection } from '@page-sections/svelte';
</script>
<RichTextSection section={{ id: 'notes', title: 'Notes', headline: 'Before you begin',
  format: 'markdown', body: 'Bring **comfortable shoes**.\n\n- Meet at the gate\n- Borrow tools from the shed\n\n[More information](/visit)' }} />
```

## Props and configuration

The only component prop is required `section: Omit<RichTextSectionData, 'type'>`. It includes every [SectionDefinition field](https://github.com/LauridBergjohann/page-sections/wiki/Section-and-ContentGrid), plus:

| Field | Type | Default |
| --- | --- | --- |
| `body` | `string`, required | No default |
| `format` | `'markdown'` or `'text'` | Markdown when omitted |

The data-driven discriminator is `richText`. There are no children, parser-options or plugin props. Use a custom Section/renderer if you need another markup pipeline.

## Rendering and styling

Markdown uses markdown-it with `html: false`, `linkify: true`, `typographer: false`. Raw HTML is escaped and the parser rejects dangerous link protocols. Plain text is escaped by Svelte and uses `white-space: pre-line`. This is not an arbitrary HTML renderer.

The `.ps-prose` wrapper provides line spacing, overflow wrapping, scrollable code/table content and media width constraints. Section controls its width, background and padding. Markdown headings are rendered as authored; choose levels that fit the surrounding page hierarchy. Links and text are present during SSR and do not need JavaScript.

Related: [Section and ContentGrid](https://github.com/LauridBergjohann/page-sections/wiki/Section-and-ContentGrid), [Data Models and Custom Sections](https://github.com/LauridBergjohann/page-sections/wiki/Data-Models-and-Custom-Sections).
