# Hero Image Rotation Feature

This document details the hero image rotation feature implemented on the main splash/landing page of My Remarkably Organized Planner Wizard.

## Overview

The hero section features a rotation of the main year view and 25 template previews. It uses a lightweight, client-side lazy-loading logic with a smooth cross-fade animation to keep initial load times minimal while providing an engaging visual rotation.

## Behavior

1. **Lazy Loading**: Instead of loading all 26 preview images on page load, only the active image (initially the Year View image) is loaded.
2. **Sequential Preloading**: Every 5 seconds, the index of the next image in the rotation sequence is calculated and assigned to a `nextImage` source. The browser begins downloading the image in the background.
3. **Smooth Cross-Fade**: Once the next image's `onload` event fires, the component triggers a transition state. The current active image transitions from `opacity: 1` to `opacity: 0`, while the next image transitions from `opacity: 0` to `opacity: 1` over a 500ms duration.
4. **Layout Continuity**: The active image determines the layout flow dimensions of the container. Fading it out does not collapse the wrapper, ensuring layout stability and preventing shifts when aspect ratios vary.
5. **State Transition**: Once the fade completes, the next image is promoted to the active image, the temporary preloaded element is removed, and the timer starts for the next rotation.

## Implementation Details

- **State Management**: Svelte 5 reactive runes (`$state` and `$derived`) manage indices and transition states.
- **Component**: [PreviewSection.organism.svelte](file:///home/xopher/www/x/remarkably-organized/src/lib/components/organisms/PreviewSection.organism.svelte)

---

⬅️ **[Back to Planner Features](planner_features)** | 🏠 **[Back to Wiki Home](Home)**
