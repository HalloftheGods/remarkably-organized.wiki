# Presets Library

The Presets Library provides starter configurations that configure the planner's layout, design, typography, and collections instantly.

## Predefined Presets

Standard configurations are defined under the [presets/](file:///home/xopher/www/x/remarkably-organized/src/lib/data/presets/) directory:

- **Minimalist**: Clean slate with calendar views only and no daily or weekly notes.
- **Productivity**: Default setup with balanced layouts for daily tasks.
- **TimeBlocker**: Rigid time-blocking templates for deep focus.
- **Mindfulness**: Combines productivity with reflection and gratitude tracking.
- **The Student**: Semester-based tracking with class schedules, assignment deadlines, and grade rosters.
- **The Educator**: Lesson plans, class rosters, grade trackers, and curriculum calendars for teachers.
- **The Lifelong Learner**: Track self-paced courses, reading lists, skill acquisition, and personal insights.
- **The Linguist**: Master new languages with vocabulary logs, grammar drills, and daily immersion tracking.
- **The Astrologer**: An occult study of the stars. Track lunar phases, chart transits, and manifest your intentions.
- **Engineer**: Numbered lists, scrum standup notes, and sprint planning.
- **Manager**: Meeting minutes, habit trackers, and finance logs.
- **Quarterly**: 90-day strategy layouts with sprints.
- **ADHD Focus**: High-contrast, large-font layout with minimal clutter.
- **Sketchpad**: Dotted-grid canvas for bullet journaling.
- **Wellness**: Workout logs, meal planners, and habit tracking.
- **Author's**: Specialized personal configuration with dark backgrounds.

## Top Planners Category

The library features a "Top Planners" category (previously "All Presets") that highlights the most popular templates:

- **Filtering**: Instead of displaying every single configuration, this category displays only presets that have been downloaded/planned at least once (i.e. `planned` load count > 0).
- **Sorting**: Presets in the "Top Planners" category are ordered dynamically based on their total "planned" count in descending order.
- **Other Categories**: Presets remain organized under their respective category tabs (e.g., Essentials, Wellness), where all templates belonging to that category are visible.

## State Persistence, Selection & URL Tracking

When a preset is loaded (via the wizard or a preset link like `/planner/preset-id` or `/planner?preset=preset-id`):

1. The configuration is deserialized into the global `settings` state using `settings.deserialize(...)`.
2. The selected preset's ID is saved in `localStorage` under the key `ro_selected_preset_id`.
3. A reactive state variable `selectedPresetId` in the wizard tracks this value to apply the `.selected` style class to the active card.
4. If the active configuration matches the preset configuration exactly, the URL pathname is clean-coded to `/planner/preset-id` and search params are removed.
5. If the user modifies any setting so that the configuration differs from the preset configuration, the URL is immediately updated to `/planner/<compressed-edits>` using LZString to encode their customized settings.
6. If the user reverts all changes back to match the preset exactly, the URL is restored back to `/planner/preset-id`.

## Custom Presets

Users can save their current setup as a custom preset in the Backup & Export step:

- Custom presets are serialized into JSON format.
- Stored as an array in `localStorage` under `ro_custom_presets`.
- Users can name, assign icons, select, and delete these presets directly from the library.

## Setup Wizard Integration & Flow

In the wizard setup step:

- Clicking a standard preset card or a custom preset card updates the configuration.
- The clicked card is highlighted immediately using active borders and background state.
- After a `400ms` delay (providing visual selection feedback), the wizard automatically advances to the Design step (`activeStep = 1`).
- Clicking "build your layout from scratch" clears the selection highlight, removes `ro_selected_preset_id` from `localStorage`, and advances directly to the next step.

## Typography Selection & Preview

In the **Design & Typography** step, typography configuration is displayed using stacked, inline preview rows rather than traditional dropdowns:

- **Vertical Stacked Rows**: The Body Font and Display Font settings are presented as separate horizontal rows aligned to the text baseline.
- **Dynamic Sizing & Fontface Rendering**: The label (e.g., `Body Font:`, `Display Font:`) and the active font name are rendered in the exact font face and relative size multiplier that will be used in the compiled planner document.
- **Dynamic Link Trigger**: The active font name is styled as an interactive text link. Clicking the font name opens the overlay font-picker modal.
- **Overlay Font-Picker Modal**: Shows a responsive grid of all available typefaces. Each option in the grid displays the font-family name rendered in its own fontface and scaled size multiplier, providing instant visual feedback.

## Landing Page Integration

A **Choose a Preset** call-to-action button is available on the landing/splash page ([+page.svelte](file:///home/xopher/www/x/remarkably-organized/src/routes/+page.svelte)):

- Clicking this button redirects the user to `/planner?presets=true`.
- The planner page ([+page.svelte](file:///home/xopher/www/x/remarkably-organized/src/routes/planner/+page.svelte)) detects the `presets=true` query parameter on mount, sets `showPresetsModal = true`, and suppresses the default welcome/help modal.
- When the Presets Library modal is closed, the `presets` query parameter is cleanly removed from the URL via SvelteKit's `replaceState` to prevent re-triggering the modal on subsequent page reloads.
