# Architecture: Template UI Standards

This document establishes the official coding standards for creating and maintaining Page Templates in the Remarkably Organized platform. Consistent adherence to these patterns ensures our UI remains modular, maintainable, and aligned with our atomic design system.

## 1. Root Wrapper Structure

Every template must encapsulate its content within a primary container using the standard `planner page [template-id]` class structure.

```html
<div class="planner page my-template-id">
	<!-- Template content goes here -->
</div>
```

## 2. Scoped SCSS Styling

To prevent CSS leakage and maintain clean HTML markup, all template-specific styling must be placed in a `<style lang="scss">` block at the bottom of the file.

- **Nesting:** All rules MUST be nested under the specific `.[template-id]` class.
- **No Inline Styles:** Avoid inline `style="..."` unless absolutely necessary for dynamic layout calculations.

```html
<style lang="scss">
	.my-template-id {
		.header-section {
			@apply flex gap-4;
		}
	}
</style>
```

## 3. Tailwind via `@apply`

We exclusively use Tailwind CSS utilities, but to keep our template HTML clean and readable (Atomic Design), apply these utilities inside the nested SCSS using `@apply`.

```scss
// Do this:
.stat-box {
	@apply bg-[var(--bg-subtle)] 
	flex flex-col p-4 
	rounded-md 
	border border-[var(--outline)];
}

// Don't do this in HTML:
// <div class="flex flex-col p-4 bg-[var(--bg-subtle)] rounded-md border border-[var(--outline)]">
```

## 4. Global Utilities (`utilities.css`)

Structural UI elements that are reused across multiple templates must be abstracted into `src/lib/styles/utilities.css` under `@layer components` and `.planner.page` wrapper.

Current standardized elements include:

- `.field` (includes `.title` and `.content`)
- `.section-header`
- `.row-item`
- `.checkbox`
- `.label`
- `.line` and `.lines`

## 5. Standardized Configuration State

Use Svelte 5 `$derived` state to seamlessly handle user settings. Ensure that orientation and emoji toggles are processed uniformly across templates.

```typescript
<script lang="ts">
	import type { PlannerSettings } from '$lib';

	let { settings = {} as PlannerSettings } = $props();

	const showEmoji = $derived(!settings?.emojis?.disable);
	const isLandscape = $derived(settings?.design?.orientation === 'landscape');

	// Conditionally adjust row counts based on orientation
	const nRows = $derived({
		main: isLandscape ? 4 : 8,
		notes: isLandscape ? 2 : 3,
	});
</script>
```
