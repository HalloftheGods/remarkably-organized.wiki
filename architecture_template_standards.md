# Architecture: Template UI Standards

This document establishes the official coding standards for creating and maintaining Page Templates in the My Remarkably Organized Planner Wizard platform. Consistent adherence to these patterns ensures our UI remains modular, maintainable, and strictly aligned with our atomic design system.

## 1. Root Wrapper Structure (NO Raw HTML)

Templates are strictly layout composers. **No raw HTML elements (`div`, `header`, `span`, etc.) are permitted at the template level.**

Every template must encapsulate its content using the `PlannerPage` atom, and use corresponding atoms/molecules for internal layout.

```svelte
<script lang="ts">
	import PlannerPage from '$atoms/PlannerPage.svelte';
	import PlannerHeader from '$atoms/PlannerHeader.svelte';
	import { Field } from '$atoms';
</script>

<PlannerPage class="my-template-id">
	<PlannerHeader>
		<Field i="📅">My Template Title</Field>
	</PlannerHeader>

	<!-- Template content constructed via Molecules and Organisms -->
</PlannerPage>
```

## 2. Scoped SCSS Styling & Global Utilities

To prevent CSS leakage and maintain clean components, do not use complex, concatenated inline styles (`style="..."`) or excessive Tailwind chains within templates.

- **Global Layout:** Use our global utilities in `utilities.css` for standardized elements like `.row-item`, `.line`, or `.ledger-row`.
- **Component Styling:** Specific layout grids or visual configurations should be abstracted down to their respective Molecules or Organisms.
- **Dynamic CSS Vars:** If a template must pass dynamic variables (like scaling or offsets), pass them to the `PlannerPage` atom or use a clean `@const` mapping.

## 3. Tailwind via `@apply` in Lower Levels

We exclusively use Tailwind CSS utilities. To keep markup clean, apply these utilities inside the nested SCSS using `@apply` within the **Atoms, Molecules, and Organisms**, keeping the Template layer purely structural.

```scss
// In a Molecule or Atom component
.stat-box {
	@apply bg-[var(--bg-subtle)] 
	flex flex-col p-4 
	rounded-md 
	border border-[var(--outline)];
}
```

## 4. Global Utilities (`utilities.css`)

Structural UI elements that are reused across multiple components are abstracted into `src/lib/styles/utilities.css` under `@layer components` and the `.planner.page` wrapper.

Current standardized elements include:

- `.field` (includes `.title` and `.content`)
- `.section-header`
- `.row-item`
- `.checkbox`
- `.label`
- `.line` and `.lines`

## 5. Semantic Markup & Atoms

Always utilize semantic logic-less layout atoms (e.g., `<PlannerHeader>`, `<PlannerPage>`) and specialized atoms like the `<Field>` component. The `<Field>` component automatically handles rendering emojis, applying the standardized `utilities.css` styles for headers/labels, and keeps the markup concise.

```svelte
<!-- Do this: -->
<PlannerHeader>
	<div class="field flex-2">
		<Field i="💲">Starting Balance</Field>
	</div>
</PlannerHeader>

<!-- Don't do this (Raw HTML is banned in templates): -->
<header class="flex...">
	<div class="flex-1 flex-col-1">
		<strong class="...">STARTING BALANCE</strong>
		<div class="...">
			{#if showEmoji}<span class="...">💲</span>{/if}
		</div>
	</div>
</header>
```

## 6. Standardized Configuration State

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
