# Theme Gallery

This document details the theme gallery design and swatch layouts.

## Overview

The Theme Gallery provides a paint-swatch card layout for browsing and selecting themes instantly. Each swatch displays:

1. **Sidebar swatch**: The navigation bar background showing the clean name of the theme (minus emojis) rendered vertically in the theme's sidebar font face.
2. **Main area**: Four stacked color strips representing the theme's colors:
   - **BG**: The background color box, which displays typographic specimens for the three main font layers of the theme (Cover Page, Display Titles, and Body Text) styled in their respective font faces and the theme's text color:
     - `Cover Page • AaBbCc 1, 2, 3`
     - `Display Titles • AaBbCc 1, 2, 3`
     - `Body Text • AaBbCc 1, 2, 3`
   - **TXT**: The text color strip.
   - **LINE**: The line color strip.
   - **DOTS**: The dot color strip.
3. **Swatch hole**: A decorative punch-hole at the top-center of the card to mimic real paint swatches.

## Behavior

- **Hover Effect**: Hovering over a card shifts it upwards slightly and increases its shadow to create a premium feel.
- **Selection**: Clicking any swatch applies the theme colors, typography fonts, cover styles, and sidebar/topbar settings instantly.

## Implementation Details

- **Modal Component**: [ThemePickerModal.organism.svelte](file:///home/xopher/www/x/remarkably-organized/src/lib/components/organisms/ThemePickerModal.organism.svelte)
- **State Integration**: [WizardDesign.organism.svelte](file:///home/xopher/www/x/remarkably-organized/src/lib/components/organisms/wizard/WizardDesign.organism.svelte)
- **Theme Definitions**: [themes.ts](file:///home/xopher/www/x/remarkably-organized/src/lib/data/themes.ts)

---

⬅️ **[Back to Planner Features](planner_features)** | 🏠 **[Back to Wiki Home](Home)**
