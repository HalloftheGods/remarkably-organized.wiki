# Template Image Downloader

The template preview components support direct high-resolution image downloads. Users can export any template's visual preview as a PNG file directly from the thumbnail view.

## Features

- **Hover FAB Trigger**: A floating action button (FAB) appears on the bottom-right corner of the template thumbnail when hovered.
- **High-Resolution Export**: Captures the exact layout rendering of the template at a high resolution (702px width scaled to the design's aspect ratio, captured with a 2x pixel ratio for premium quality).
- **Silent Feedback**: Shows a loading indicator during capture and uses the global toast system to notify the user upon success or failure.

## Technical Implementation

The feature is integrated directly into the atomic `TemplateThumbnail` component:

- **Component**: [TemplateThumbnail.svelte](file:///home/xopher/www/x/remarkably-organized/src/lib/components/TemplateThumbnail.svelte)
- **Library Used**: `html-to-image` (`toPng`)
- **Isolation**: Clones the page render container off-screen to run the capture without affecting the on-screen UI layout or size.
- **Safety**: Automatically strips the downloader FAB from the cloned element before capturing to ensure it is not present in the exported image.

---

⬅️ **[Back to Planner Features](planner_features.md)** | 🏠 **[Back to Wiki Home](Home.md)**
