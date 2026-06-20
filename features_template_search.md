# Template Gallery & Filter Search Feature

This document details the template search features implemented in the remarkably-organized planner template gallery and filter carousel.

## Overview

We provide two primary ways to search and filter templates:
1. **Gallery Modal Search**: A search box placed in the top-right corner of the template gallery modal (`GalleryModal.svelte`). This search box allows the user to filter the entire list of available templates by name or configuration key/value.
2. **Filter Carousel Menu Search**: A search bar at the top of the Filter Carousel side menu on the `/templates` page. This lets the user quickly search and find specific templates in the custom listbox to toggle filters/selections.

## 1. Gallery Modal Search

### User Flow & Behavior

1. **Active Searching**: When the user types into the search box, a dynamic **Results** category tab is added to the categories header.
2. **Auto-Switching**: Typing automatically focuses the **Results** tab so matching templates are instantly visible.
3. **Restoring State**: If the search query is cleared, the **Results** tab is removed and the user returns to their previously selected category tab.
4. **Interactive Controls**: A clear button `✕` is provided within the search input to instantly reset the query.

### Implementation Details

- **State Management**: Search state is managed via Svelte 5 reactive runes (`$state` and `$derived.by`).
- **Dynamic Derivation**: The results are derived on the fly without state duplication from standard template categories.
- **Component**: [GalleryModal.svelte](file:///home/xopher/www/x/remarkably-organized/src/routes/planner/GalleryModal.svelte)

---

## 2. Filter Carousel Search

### User Flow & Behavior

1. **Active Filtering**: The search bar sits directly at the top of the "Filter Carousel" drawer panel.
2. **Instant Response**: As the user types, the list of available templates immediately filters down to show matching items.
3. **Keyboard Navigation Support**: Navigating items via Arrow keys works seamlessly on the filtered subset.

### Implementation Details

- **State Management**: Controlled by Svelte 5 reactive query state (`searchQuery`) and a derived list (`searchedAvailableTemplates`).
- **Component**: [+page.svelte](file:///home/xopher/www/x/remarkably-organized/src/routes/templates/%5B%5Bsettings%5D%5D/+page.svelte)

---

⬅️ **[Back to Planner Features](planner_features)** | 🏠 **[Back to Wiki Home](Home)**
