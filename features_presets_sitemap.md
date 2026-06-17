# Searchable Presets Library and SEO Sitemap Generator

This document covers the searchable Presets Library route (`/presets`), the dynamically updating planner titles, the markdown sharing features, and the automated sitemap generator script.

## 1. Searchable Presets Library Route (`/presets`)

The presets library is exposed as a dedicated, fully indexable, and searchable public route at `/presets` (+page.svelte):

- **Search Capabilities**: Dynamic search filtering matches against preset names, categories, and description fields.
- **Category Tabs**: Users can narrow down setups via category filters (Essentials, Work, Academic, Lifestyle, Wellness, Hobbies). Tabs are rendered as crawler-friendly links (`/presets/CATEGORY`) to allow search engines to index them as distinct static pages.
- **Route Structure**: Dynamic routing is resolved via `src/routes/presets/[[category]]/+page.svelte` using optional parameter SvelteKit routing.
- **Direct Links**: Each card renders a direct, SSR-friendly link to `/planner?preset=<presetId>&print=1`.
- **Markdown Copier**: A dedicated button compiles a markdown formatted checklist of all presets with emojis and links, and copies it directly to the clipboard (useful for sharing on Reddit, blogs, or templates lists).

## 2. Dynamic High-SEO Page Titles

All routes have been standardized to implement clean, high-performance SEO page titles:

- **Landing Page (`/`)**: `My Remarkably Organized Planner Wizard — Custom Planner Builder for reMarkable & E-Ink Tablets`
- **Presets Library (`/presets/[[category]]`)**:
  - If no category is selected: `E-Ink Planner Presets Library — My Remarkably Organized Planner Wizard`
  - If a category is selected (e.g. `/presets/work`): `{CategoryName} Custom E-Ink Planner Presets — My Remarkably Organized Planner Wizard` (with dynamic category-specific meta descriptions for targeted crawling).
- **Privacy Policy (`/privacy`)**: `Privacy Policy — My Remarkably Organized Planner Wizard`
- **Terms of Service (`/terms`)**: `Terms of Service — My Remarkably Organized Planner Wizard`
- **Planner Route (`/planner/[[settings]]`)**:
  - Automatically reads the `preset` query parameter via the load function (+page.ts).
  - If a preset is loaded: `{preset.name} Custom E-Ink Planner — My Remarkably Organized Planner Wizard`
  - Otherwise: `Custom E-Ink Planner Builder — My Remarkably Organized Planner Wizard`

## 3. Sitemap Generator Script

A TypeScript script (`scripts/generate-sitemap.ts`) automatically generates `static/sitemap.xml`:

- It includes the static pages (`/`, `/planner`, `/presets`, `/privacy`, `/terms`).
- It processes all presets from the `src/lib/data/presets` data module.
- It creates a direct, crawlable absolute locator link: `https://planner.mycompassconsulting.com/planner?preset=<presetId>&print=1`.

### Running the Generator

You can rebuild the sitemap dynamically by running:

```bash
pnpm run generate-sitemap
```

This script runs pre-deployment to update the `sitemap.xml` that crawlers download.
