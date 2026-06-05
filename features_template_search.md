# Template Gallery Search Feature

This document details the template search feature implemented in the remarkably-organized planner template gallery.

## Overview

A search box is placed in the top-right corner of the template gallery modal (`GalleryModal.svelte`). This search box allows the user to filter the entire list of available templates by name or configuration key/value.

## User Flow & Behavior

1. **Active Searching**: When the user types into the search box, a dynamic **Results** category tab is added to the categories header.
2. **Auto-Switching**: Typing automatically focuses the **Results** tab so matching templates are instantly visible.
3. **Restoring State**: If the search query is cleared, the **Results** tab is removed and the user returns to their previously selected category tab.
4. **Interactive Controls**: A clear button `✕` is provided within the search input to instantly reset the query.

## Implementation Details

- **State Management**: Search state is managed via Svelte 5 reactive runes (`$state` and `$derived.by`).
- **Dynamic Derivation**: The results are derived on the fly without state duplication from standard template categories.
- **Component**: [GalleryModal.svelte](file:///home/xopher/www/x/remarkably-organized/src/routes/planner/GalleryModal.svelte)

---

⬅️ **[Back to Planner Features](planner_features.md)** | 🏠 **[Back to Wiki Home](Home.md)**
