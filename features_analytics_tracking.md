# Analytics & Stats Tracking

This document describes the analytics tracking system, page tracking, and telemetry event structure implemented in the My Remarkably Organized Planner Wizard.

## 1. Page Tracking & Duplicate Prevention

Page tracking uses Google Analytics 4 (GA4). To prevent duplicate pageviews on initial load:

- Automatic pageview measurement is disabled in `src/app.html` via `gtag('config', 'G-X05Y7GYB0V', { send_page_view: false });`.
- The SvelteKit `afterNavigate` router lifecycle callback in `src/routes/+layout.svelte` triggers the `trackPageView` utility on every navigation.
- This ensures exactly one pageview is logged per route transition, utilizing the correct page title set by the Svelte page head.

## 2. Session-Based Visitor & Stats Hooks

To count community stats correctly and prevent double-counting on refresh, we implement session-based deduplication:

- On initial page load of `/` (splash) or `/planner`, we check `sessionStorage.getItem('ro_visited')`.
- If it is not set, we store `'true'` in `sessionStorage` and send a `visits` event post to `/api/stats`.
- Direct entries to `/planner` (bookmarks/shares) count as visits, but subsequent navigations or refreshes do not double-increment the counter.
- Other stats hooks include:
  - **`created`**: Sent once when landing on `/planner`.
  - **`printed`**: Sent when generating the planner PDF.
  - **`shared`**: Sent when sharing configurations.
  - **`time_creating`**: Periodically tracks and reports active creation time.

## 3. Telemetry Event Schema

Telemetry events are triggered throughout the application via the `trackEvent(eventName, params)` utility in `src/lib/analytics.ts`.

### Wizard Events

- **`wizard_open`**: Logged when the planner wizard is opened.
- **`wizard_close`**: Logged when the planner wizard is closed.
  - `step`: ID of the wizard step active when closed.
- **`wizard_step_view`**: Logged when transitioning between steps in the wizard.
  - `step_index`: Index of the step (0-10).
  - `step_id`: ID of the step (e.g. `welcome`, `presets`, `design`, `export`).
  - `step_title`: Visual title of the step.
- **`wizard_preset_select`**: Logged when selecting a planner template preset.
  - `preset_id`: ID of the selected preset (e.g. `creative-writer`, `scratch`).
  - `preset_name`: Name of the selected preset.
  - `is_custom`: Boolean indicating if it is a user-created custom preset.
- **`wizard_preset_save`**: Logged when a new custom preset is created.
  - `preset_id`: Unique ID of the created preset.
  - `preset_name`: Name of the custom preset.
- **`wizard_preset_delete`**: Logged when a custom preset is deleted.
  - `preset_id`: ID of the deleted preset.
- **`wizard_config_change`**: Logged when configuration parameters are adjusted inside the wizard.
  - `step`: Active step name (e.g. `design`, `cover`).
  - `setting_name`: Changed setting key (e.g. `theme`, `fontDisplay`, `colorBg`).
  - `setting_value`: Selected value or `updated` flag.
- **`wizard_calendar_add`**: Logged when a calendar is added for event sync.
  - `name`: Calendar name.
  - `url`: Calendar ICS link.
- **`wizard_calendar_sync`**: Logged when a calendar event sync is run.
  - `name`: Calendar name.
- **`wizard_calendar_delete`**: Logged when a calendar configuration is deleted.
  - `name`: Calendar name.
- **`wizard_export_action`**: Logged when taking export/actions on the final wizard step.
  - `action`: Fired action (`download_json`, `copy_link`, `print`, `reset`).
- **`wizard_finish`**: Logged when completing the wizard successfully.

### Other Telemetry Events

- **`template_picker_select`**: Logged when selecting a page template from the gallery picker.
  - `template_value`: Page template ID.
  - `previous_template`: Pre-existing page template ID.
  - `is_wizard`: Boolean indicating if the gallery picker was opened from the wizard context.
- **`config_change`**: Logged when settings are changed from the side panels.
- **`preset_action`**: Logged when managing configuration backups.
- **`share_action`**: Logged when sharing via the share floating button.
