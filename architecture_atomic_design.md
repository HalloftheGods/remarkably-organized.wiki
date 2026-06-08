# Atomic Design Architecture

A component organization pattern to ensure structure, readability, and consistency across My Remarkably Organized.

## Core Rules

1. **No Raw HTML in Higher Levels:** Raw HTML elements (`div`, `p`, `h1`, `a`, `img`, `span`, etc.) are restricted to the **Atoms** level. Molecules, organisms, templates, and views must only compose other Svelte components.
2. **Commentless Code:** Code must be self-documenting and avoid comments.
3. **Named Conditionals:** Store conditional checks in descriptive boolean variables before using them in `if` statements or ternary operators.

## Hierarchy

```
src/lib/components/
├── atoms/          # Wrappers around single HTML elements (e.g. Box.atom, Text.atom, Link.atom)
├── molecules/      # Groups of atoms with no raw HTML
├── organisms/      # Groups of molecules and atoms with no raw HTML
├── page-layouts/   # High-level layouts and structures (e.g. LandingLayout.layout, Page.layout)
├── templates/      # Individual planner page templates (e.g. AgendaDay.template, CalendarMonth.template)
└── views/          # Route pages that instantiate page-layouts and templates
```

### Atoms (Single Elements)

Atoms are the only components permitted to render raw HTML tags. They wrap a single element and pass-through props, attributes, and styles.

- [Box.atom.svelte](file:///home/xopher/www/x/remarkably-organized/src/lib/components/atoms/Box.atom.svelte): A structural wrapper (div, section, main, footer).
- [Text.atom.svelte](file:///home/xopher/www/x/remarkably-organized/src/lib/components/atoms/Text.atom.svelte): A typography element (p, span, small, headings).
- [Link.atom.svelte](file:///home/xopher/www/x/remarkably-organized/src/lib/components/atoms/Link.atom.svelte): A navigation anchor.
- [Image.atom.svelte](file:///home/xopher/www/x/remarkably-organized/src/lib/components/atoms/Image.atom.svelte): A media image element.
- [Icon.atom.svelte](file:///home/xopher/www/x/remarkably-organized/src/lib/components/atoms/Icon.atom.svelte): An SVG or Iconify wrapper.
- [Divider.atom.svelte](file:///home/xopher/www/x/remarkably-organized/src/lib/components/atoms/Divider.atom.svelte): A vertical/horizontal spacing boundary.

### Molecules (Groups of Atoms)

Molecules combine multiple atoms to form a simple reusable UI block. They contain no raw HTML tags.

- `Field.molecule.svelte`: Standardizes the "Label + Border-bottom" pattern for form-like fields.
- `Row.molecule.svelte`: Standardizes "Checkbox + Border-bottom" task lines.
- `SectionHeader.molecule.svelte`: Standardizes section titles with consistent spacing and borders.
- `AgendaEvent.molecule.svelte`: Encapsulates timed/all-day event block logic and styles.
- `CalendarCell.molecule.svelte`: Unified wrapper for day cells in month/week views.
- `Badge.molecule.svelte`: Integrates an icon and text.
- `StatItem.molecule.svelte`: Displays a numeric stat and label.
- `VersionBanner.molecule.svelte`: Combines decorative waves and text.

### Organisms (Groups of Molecules & Atoms)

Organisms represent distinct sections or features. They contain no raw HTML tags.

- `HeroSection.organism.svelte`: Combines title heading, subtitle paragraph, begin button, and stats.
- `PreviewSection.organism.svelte`: Combines product preview image, badges, and layout blocks.
- `Footer.organism.svelte`: Combines legal text, links, and copyright notices.

### Templates (Layout structures)

Templates define how organisms and molecules are laid out on a page. They do not contain content specific to a route or state.

- `LandingLayout.template.svelte`: Grid structures for the landing page layout.

### Views (Routes)

Svelte views (located in `src/routes/`) instantiate templates and wire them to state inputs, API endpoints, and event hooks.
