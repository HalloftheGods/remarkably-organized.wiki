# PDF Generation and Printing Pipeline

The planner platform provides a high-fidelity PDF generation pipeline to export planners for e-ink tablets (e.g. reMarkable). Both the **Print FAB** on the main dashboard and the **Print Now** action button inside the setup wizard share the same synchronized flow.

## Features

- **Sync Check**: Checks if calendars require synchronization before generating the PDF. Shows a `SyncPromptModal` if calendars are missing events.
- **Preparing Loader Overlay**: Displays a premium glassmorphic overlay indicating rendering progress (`isPreparingPrint` state).
- **Client-Side jsPDF Generator**: Generates a high-quality, multi-page PDF on the client side using `jsPDF` by capturing pages off-screen.
- **Clean Offscreen Rendering**: Renders pages off-screen in a temporary layout container to ensure styles settle and browser UI/overlays are not captured.

## Technical Flow

```mermaid
graph TD
    A[Trigger Print Action] --> B{Any calendar needs sync?}
    B -- Yes --> C[Show SyncPromptModal]
    B -- No --> D[executePrint]
    C -- "Sync Now & Print" --> E[Import Events] --> D
    C -- "Print Anyway" --> D
    D --> F[Show Preparing Overlay]
    D --> G[Offscreen Page Rendering]
    G --> H[Add Page images to jsPDF Document]
    H --> I[Save PDF & Hide Overlay]
```

## Component and Style Sources

- **Print Handler**: Located in `handlePrint`, `executePrint`, and `handleSyncAndPrint` in [src/routes/planner/+page.svelte](file:///home/xopher/www/x/remarkably-organized/src/routes/planner/+page.svelte).
- **Wizard Trigger**: Integrates the `onPrint` callback passed from [src/routes/planner/HelpModal.svelte](file:///home/xopher/www/x/remarkably-organized/src/routes/planner/HelpModal.svelte) to the export page in [src/routes/planner/wizard/WizardExport.svelte](file:///home/xopher/www/x/remarkably-organized/src/routes/planner/wizard/WizardExport.svelte).

---

⬅️ **[Back to Planner Features](planner_features)** | 🏠 **[Back to Wiki Home](Home)**
