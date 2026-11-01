# Pro Packs: Premium Theme Collections & Template Packs

The Pro license is sold as **six theme collections and six template packs**, each with a story and an audience, instead of a flat list. Device sizes stay free; these are the paid hook.

Every item is built e-ink first: light paper, near-black ink, rules dark enough to survive the reMarkable 2's grayscale, and (for color themes) muted pigments that render well on Paper Pro and still hold 4.5:1 text contrast in grayscale.

## Theme collections (31 themes) · `src/lib/data/themes/collections.ts`

| Collection | Themes | Pitch |
|---|---|---|
| ✏️ Graphite Atelier | Vellum, Charcoal Study, Newsprint, Silverpoint, Woodcut, Pencil Box | Pure grayscale, drawn for reMarkable 2 |
| 🎨 Gallery Inks | Terracotta & Sage, Indigo Ledger, Riso Duo, Botanical Press, Ochre Studio, Tidepool | Muted pigments made for Paper Pro color |
| 📚 The Scholar's Library | Marginalia, Codex, Swiss Grid, Field Notes, Typeset, Kyoto Washi | Typography from the history of the written page |
| 🗓️ The Almanac | Frost, Bloom, Solstice, Harvest | One theme per season, swap as the year turns |
| 🧭 The Wayfinder | Cartographer, Ship's Log, Observatory, Expedition, Trailhead | Maps, logbooks and night skies |
| 🧠 Clear Mind | Hyperlegible, Lexend Focus, Low Stim, Bold Anchor | Accessibility and focus (low vision, dyslexia, ADHD) |

Each theme carries `collection: '<id>'`. The Theme Gallery has collection filter chips with the story, and swatches show a collection tag. Eight fonts were added to `font.helper.ts` for these (Atkinson Hyperlegible, Lexend, Courier Prime, Special Elite, IM Fell English, Fraunces, Space Grotesk, Shippori Mincho).

## Template packs (27 Pro templates) · `src/lib/data/template-packs.ts`

| Pack | Templates (value) |
|---|---|
| 🕯️ The Reflective Ritual | `morning-pages`, `dream-journal`, `review-month`, `year-in-pixels`, `year-north-star` |
| 🧠 Deep Work Studio | `cornell-notes`, `kanban-board`, `decision-matrix`, `brain-dump`, `time-audit` |
| 💰 Money Clarity | `debt-snowball`, `savings-challenge`, `subscription-tracker`, `bill-tracker`, `net-worth-tracker` |
| 🌿 Body Wisdom | `sleep-log`, `cycle-tracker`, `symptom-tracker`, `running-log` |
| 🎨 The Maker's Bench | `storyboard`, `story-beat-sheet`, `practice-log`, `lined-music-staff`, `lined-calligraphy` |
| 🐉 Worldbuilder | `grid-hex`, `grid-isometric`, `campaign-session` |

Each entry in `templates.ts` has `isPro: true`, `isNew: true` and `pack: '<id>'`. The Template Gallery opens on a **Pro Packs** tab that groups pages by pack with its story. They also appear in their normal categories (Productivity, Wellness, HomeLife, Sketchpads…).

Timeframe-aware values: `year-in-pixels` and `year-north-star` are offered as year notes, `review-month` as month notes; the rest work anywhere, including collections.

Shared styling primitives live at the end of `src/lib/styles/utilities.css` (`.ro-cap`, `.ro-hint`, `.ro-box`, `.ro-sq`, `.ro-pip(s)`, `.ro-dotted`).

## Bundle presets (one per pack)

The Reflective Year (Vellum), The Deep Work Scholar (Swiss Grid), Money Clarity (Indigo Ledger), Body Wisdom (Bloom Almanac), The Maker's Bench (Ochre Studio), The Worldbuilder (Cartographer).

## Adding to a pack

1. Build `src/lib/components/templates/X.template.svelte` (use the `ro-*` primitives, keep rules on `var(--outline)`).
2. Export it from `templates/index.ts`, add a branch in `page-layouts/Page.layout.svelte` (above the generic `lined`/`grid` branches if the value starts with those words), add the value to `PageTemplate` in `types/template.d.ts`.
3. Add the entry to `data/templates.ts` with `pack`, and a prefix to `data/template-categories.ts`.
