# Planner Architecture

Technical architecture of the My Remarkably Organized Planner Wizard.

## Tech Stack

- **Framework:** SvelteKit 2 + Svelte 5 (runes mode)
- **Styling:** SCSS with `include-media` breakpoint mixins
- **Icons:** `unplugin-icons` with Iconify JSON
- **Hosting:** Cloudflare Pages (`@sveltejs/adapter-cloudflare`)
- **Calendar Parsing:** `ical.js` for ICS event imports

## Route Structure

```
src/routes/
├── +layout.svelte          # Global layout, SEO meta, BMC widget
├── +page.svelte            # Landing page
├── [...404]/+page.svelte   # 404 page
├── api/calendar/+server.ts # ICS proxy endpoint
├── fonts/                  # Font catalog and utilities
└── planner/
    ├── +page.svelte        # Main planner builder (settings + render)
    ├── +page.ts            # Page data loader
    ├── CoverPage.svelte    # Cover page component
    ├── DashboardPage.svelte# Dashboard index
    ├── YearPage.svelte     # Year spread
    ├── QuarterPage.svelte  # Quarter spread
    ├── MonthPage.svelte    # Month spread
    ├── WeekPage.svelte     # Week spread
    ├── DayPage.svelte      # Day spread
    ├── CollectionPages.svelte # Custom collection renderer
    ├── HelpModal.svelte    # Help guide modal
    ├── SideNav.svelte      # Sidebar navigation
    └── TopNav.svelte       # Top navigation bar
```

## State Management

All planner state lives in `PlannerSettings` class (`src/lib/state/planner-settings.svelte.ts`):

- Uses Svelte 5 `$state()` runes for reactivity
- All derived timeframes (years, quarters, months, weeks, days) are `$derived` computations
- Settings serialized to URL search params for shareable links
- Backup via `localStorage` and JSON export/import

## Component Library

Located in `src/lib/components/`:

| Component                         | Purpose                                                  |
| --------------------------------- | -------------------------------------------------------- |
| `Page.layout.svelte`              | Base page wrapper with sizing and navigation slots       |
| `Grid.molecule.svelte`            | Renders dotted/grid/lined/numbered/todo page backgrounds |
| `CalendarYear.template.svelte`    | Year calendar grid                                       |
| `CalendarQuarter.template.svelte` | Quarter calendar grid                                    |
| `CalendarMonth.template.svelte`   | Month calendar with optional events                      |
| `AgendaDay.template.svelte`       | Hourly daily agenda                                      |
| `AgendaWeek.template.svelte`      | Weekly agenda matrix                                     |
| `HabitsYear.template.svelte`      | Habit tracking grids                                     |
| `TaskProgress.template.svelte`    | Progress bar task list                                   |
| `MeetingMinutes.template.svelte`  | Meeting template                                         |
| `FinanceTracker.template.svelte`  | Budget tracking template                                 |
| `Toast.molecule.svelte`           | Toast notification UI                                    |

## Key Patterns

### Settings in URL

Settings are serialized as a diff against defaults and stored in the `?settings=` URL parameter. This enables shareable planner configurations.

### Intersection Observer Lazy Loading

The `intersect` action (`src/lib/helpers/intersect.action.ts`) defers rendering of off-screen pages for performance.

### Print-to-PDF

Pages are sized at 702×936px (or 1404×1872 high-res). The `@page` CSS rule is injected dynamically. All UI chrome (FABs, panels, modals) is hidden via `@media print`.

## Future Decomposition

The main `planner/+page.svelte` (1800+ lines) should be decomposed into separate sidebar panel components:

- `DesignPanel.svelte`
- `CalendarPanel.svelte`
- `ExtrasPanel.svelte`
- `BackupPanel.svelte`

---

⬅️ **[Back to Wiki Home](Home)**
