# Build Analyzer Tool

The Build Analyzer is a development utility designed to parse the output of Svelte and Vite build processes, aggregating errors and warnings into a prioritized, weighted summary. This allows developers to focus on the most problematic files first without manually scanning thousands of lines of log output.

## Purpose

Large-scale SvelteKit projects often generate significant log output during `pnpm check` and `pnpm build`. This tool:
1.  **Runs** both check and build commands.
2.  **Parses** the resulting stdout/stderr.
3.  **Prioritizes** files based on a "Weight" score.
4.  **Generates** a human-readable Markdown summary and a machine-readable JSON report.

## Usage

Run the script from the project root:

```bash
node scripts/build-analyzer.mjs
```

## Weighting System

Files are ranked by a weight score to help identify the "noisiest" parts of the codebase:
- **Error**: 10 points
- **Warning**: 1 point

A file with a weight of 100 might have 10 errors, or 100 warnings, or some combination (e.g., 8 errors and 20 warnings).

## Outputs

The script generates two files in the project root:

### 1. `build_summary.md`
A formatted Markdown report containing:
- A summary table of all problematic files sorted by weight.
- A detailed breakdown of every error and warning per file, including line numbers and messages.

### 2. `build_summary.json`
The raw parsed data in JSON format, useful for programmatic analysis or integration with other tools.

## Implementation Details

- **Script Location**: `scripts/build-analyzer.mjs`
- **Commands Executed**:
    - `pnpm check` (Svelte-check for TypeScript and Svelte-specific validation)
    - `pnpm build` (Vite build for production bundling and CSS validation)
- **Parser**: Uses regular expressions to match standard Svelte-check and Vite-plugin-svelte output formats.
