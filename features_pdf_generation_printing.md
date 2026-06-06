# PDF Generation and Printing Pipeline

The planner platform provides a high-fidelity PDF printing and generation pipeline to export planners for e-ink tablets (e.g. reMarkable). Both the **Print FAB** on the main dashboard and the **Print Now** action button inside the setup wizard share the same synchronized flow.

## Features

- **Sync Check**: Automatically checks if calendars require synchronization before opening the print dialog. Shows a `SyncPromptModal` if calendars are missing events.
- **Preparing Loader Overlay**: Displays a premium glassmorphic overlay indicating rendering progress (`isPreparingPrint` state).
- **Chunked Page Layout Painting**: Renders large numbers of pages in chunks of 50 using `requestAnimationFrame` to avoid freezing the browser's main thread and to allow styles to settle.
- **Resolution Adjustments**: Automatically applies `@page` CSS style rules dynamically according to the high-resolution setting (`enableHighResolution`).
- **Interactive Modals Hidden**: Automatically hides the wizard modal, backup menu, design panels, and helper FABs during print output via CSS `@media print` rules.

## Technical Flow

```mermaid
graph TD
    A[Trigger Print Action] --> B{Any calendar needs sync?}
    B -- Yes --> C[Show SyncPromptModal]
    B -- No --> D[executePrint]
    C -- "Sync Now & Print" --> E[Import Events] --> D
    C -- "Print Anyway" --> D
    D --> F[Show Preparing Overlay]
    D --> G[Chunked Content Visibility Toggle]
    G --> H[Open Browser Print Dialog]
    H --> I[Restore Normal UI Styles & Hide Overlay]
```

## Component and Style Sources

- **Print Handler**: Located in `handlePrint`, `executePrint`, and `handleSyncAndPrint` in [src/routes/planner/+page.svelte](file:///home/xopher/www/x/remarkably-organized/src/routes/planner/+page.svelte).
- **Wizard Trigger**: Integrates the `onPrint` callback passed from [src/routes/planner/HelpModal.svelte](file:///home/xopher/www/x/remarkably-organized/src/routes/planner/HelpModal.svelte) to the export page in [src/routes/planner/wizard/WizardExport.svelte](file:///home/xopher/www/x/remarkably-organized/src/routes/planner/wizard/WizardExport.svelte).
- **Modals Excluded**: Custom print layout selectors defined in `@media print` rules inside `+page.svelte` prevent page elements like `help-modal` or `sync-prompt-modal` from rendering in print copies.

---

⬅️ **[Back to Planner Features](planner_features)** | 🏠 **[Back to Wiki Home](Home)**
