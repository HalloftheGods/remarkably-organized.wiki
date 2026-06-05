# Emoji Handling

This document details how emojis are handled throughout the planner, including the behavior of the emoji-disabling setting.

## Disabling Emojis

When the user chooses to disable emojis in the design options, the application suppresses the rendering of icons and other temporal decorative emojis (such as year emojis, quarter emojis, and month emojis).

### Collections Emoji Behavior

Starting in version 1.1, collections with emojis in their titles (e.g., "📚 Notes", "🛒 Groceries") respect the global emoji toggle:

1. **Emojis Enabled**: The collections display their full names (including any emojis).
2. **Emojis Disabled**: Emojis are stripped from the collection titles in all rendering contexts (Cover page, Dashboard, Side Navigation, Top Navigation, and Wizard Setup).

This is achieved using the `stripEmojis` utility helper, which sanitizes the title string using a Unicode regex pattern to filter out emojis, normalize excess spaces, and trim leading/trailing whitespace.

## Setup Wizard Configuration

The setup wizard features a custom design row dedicated to Emojis (under the Typography section in Step 1):

- **Checkbox Toggle**: Positioned at the far left of the row, labeled "Yes, Emojis" when checked and "No Emojis" when unchecked.
- **Emoji Customization Inputs**: When emojis are enabled, a spaced-around row of input boxes allows the user to customize the emojis used for quarters (Q1-Q4) and months (using standard three-letter abbreviations: Jan, Feb, Mar, etc.).

---

⬅️ **[Back to Planner Features](planner_features.md)** | 🏠 **[Back to Wiki Home](Home.md)**
